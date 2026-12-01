<!-- llms: ox template, which renders files from the cluster data and the cfg and sec keys, keeps them up to date with --watch, and reloads what reads them: its functions, selectors, options, config file and grants. -->
# Render Files from the Cluster

What runs beside the cluster often needs a file saying what the cluster looks
like now: the backends of a load balancer, a hosts file, the targets of a
monitoring server, the settings of an application read from a `cfg` and a
`sec`. Written by hand, such a file is wrong after the next failover.

`ox template` renders a Go template from the cluster data and the datastore
keys, writes the result to a file, and with `--watch` renders it again each
time something the template read changes. It uses the api only, so it runs
on a cluster node or on any host with a
[context](configure.client.md) to the cluster.

> The [`template` option of the `install` keyword](apps.design.datastores.md#templates)
> answers another need: a file rendered by the agent, on the node, into the
> storage of a service, at its start. `ox template` renders a file anywhere,
> for anything, from the state of the whole cluster.

## A first template

A template is a text file where `{{ }}` holds what is read from the cluster.
This one lists the instances of a service:

```
{{- range instances "cgn1" }}
{{ .node }} {{ .avail }}
{{- end }}
```

```bash
ox template --in instances.tpl --out -
```

    node1 up
    node2 up
    node3 down

`--out -` prints the render, which is how a template is tried out. `--in -`
reads the template from the standard input.

## Write a file

```bash
ox template --in hosts.tpl --out /etc/hosts.cluster --mode 0644
```

    template: /etc/hosts.cluster written

* The file is written as a whole: what reads it sees the former content or
  the new, never a part.
* The file is written only when its content changes. Rendering twice in a row
  writes once.
* `--mode`, `--user` and `--group` set the mode and the owner. Without them,
  the file keeps those of the file replaced, and a new file is `0600`.
* A symbolic link as `--out` is refused.
* A template failing to render writes nothing, and the command exits with an
  error naming the line:

      Error: template: app.env.tpl:1:5: executing "app.env.tpl" at <key "cfg/db" "host">: error calling key: datastore cfg/db: not found

  A function not known, a `.name` no `--var` sets, a key or an object missing
  are errors, rather than holes in the file.

## Reload what reads the file

`--reload-command` names an executable file run after each write:

```bash
ox template --in haproxy.cfg.tpl --out /etc/haproxy/haproxy.cfg \
  --reload-command /usr/local/bin/haproxy-reload
```

    template: /etc/haproxy/haproxy.cfg written
    template: reloaded by /usr/local/bin/haproxy-reload

The command is a path, run with no argument and no shell: what needs
arguments goes in a script.

```bash
#!/bin/sh
haproxy -c -f "$OX_TEMPLATE_OUT" && systemctl reload haproxy
```

* `OX_TEMPLATE_OUT` holds the path of the file written.
* The command does not run when the file did not change.
* It is killed, with its children, after `--reload-timeout`, `1m` by default.
* A reload failing keeps the new file.

## Keep the file up to date

With `--watch`, the command stays, and renders the template again each time
something it read changes:

```bash
ox template --in haproxy.cfg.tpl --out /etc/haproxy/haproxy.cfg \
  --reload-command /usr/local/bin/haproxy-reload --watch
```

The command follows the [events](internals.daemon.events.md) of what the last
render read, and nothing else: a status refresh changing no value the
template read renders nothing. The reads are recorded as the template
executes, so a read under a condition, in a range, or of a computed name is
followed when the data led the render to it.

| Option | Default | |
| --- | --- | --- |
| `--delay` | `2s` | The quiet period after a change before a render: a failover changing ten values renders once. |
| `--max-delay` | `30s` | The longest wait after the first change, when the changes never stop. |
| `--node` | the node serving the api | The node serving the events, whose view of the cluster the files are written from. |

What happens when things go wrong:

| | |
| --- | --- |
| The first renders fail: a typo, an object missing, an api not answering | The command ends, for its supervisor to restart it. |
| A later render fails, as on a key removed | The last file is kept, and the command goes on watching: the file is rendered again once the value is back. |
| The api fails, or the file can not be written | Tried again 5s later. |
| The events stream is lost | Opened again. The stream replays the current data first, and the files are written once it has. |

`SIGHUP` reads the templates again, so a template is edited without
restarting the command.

### As a systemd unit

A watcher is a daemon, and wants a supervisor. For example:

```ini
[Unit]
Description=Render the haproxy configuration from the cluster
After=network-online.target

[Service]
ExecStart=/usr/bin/ox template --config /etc/ox/template.yaml --watch
ExecReload=/bin/kill -HUP $MAINPID
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

## Several templates in one process

`--config` names a yaml file listing the templates, instead of `--in` and
`--out`. One process then renders them all, from one events stream and one
copy of the cluster data:

```yaml
vars:
  env: prod
templates:
  - in: /etc/ox/haproxy.cfg.tpl
    out: /etc/haproxy/haproxy.cfg
    mode: "0644"
    reload_command: /usr/local/bin/haproxy-reload
  - in: /etc/ox/certs.pem.tpl
    out: /etc/haproxy/certs.pem
    reload_command: /usr/local/bin/haproxy-reload
    reload_timeout: 30s
  - in: /etc/ox/targets.json.tpl
    out: /etc/prometheus/targets.json
    mode: "0644"
```

Each template has its `in`, `out`, `mode`, `user`, `group`, `reload_command`
and `reload_timeout`.

* All the templates changed are rendered before a file is written.
* A reload command named by several templates runs once, after their files
  are written, with `OX_TEMPLATE_OUT` naming them, space separated. Above,
  haproxy is reloaded once for a change of both its configuration and its
  certificates.
* Without `--watch`, and at the first renders of a watch, no file is written
  when one template fails. Later, a template failing keeps its file, and the
  others are written.
* `--var` replaces a var of the file.
* `SIGHUP` reads the file and the templates again. An invalid file keeps the
  former templates. The file of a template no longer named is left as it is.

## What a template reads

### Paths

A path names an object as everywhere else: `prod/cfg/db`. A path of two
elements, as `cfg/db`, or of one, as `web`, is of the root namespace.

A path of the `.` namespace, as `./cfg/db`, is relative to `--namespace`, so
one template serves several namespaces:

```bash
ox template --in app.env.tpl --out /etc/app/prod.env --namespace prod
ox template --in app.env.tpl --out /etc/app/dev.env --namespace dev
```

### Variables

`--var key=value`, repeatable, and the `vars` of a `--config` file, are read
as `.key`:

```
environment = {{ .env }}
```

### Datastore keys

| Function | Returns |
| --- | --- |
| `key "path" "name"` | The decoded value of a key of a `cfg` or a `sec`. An error when the datastore or the key is missing. |
| `keyOr "path" "name" "default"` | The value, the default when missing. |
| `keyExists "path" "name"` | True when the key exists. |
| `keyNames "path" ["glob"]` | The sorted names of the keys, of those matching the pattern if one is given. |

```
DB_HOST={{ key "./cfg/db" "host" }}
DB_PORT={{ keyOr "./cfg/db" "port" "5432" }}
DB_PASSWORD={{ key "./sec/db" "password" }}
{{- range keyNames "./cfg/features" "flag_*" }}
{{ upper . }}={{ key "./cfg/features" . }}
{{- end }}
```

The file is rendered again when a datastore it read changes.

### Keywords

| Function | Returns |
| --- | --- |
| `config "path" "section.option"` | The value of a keyword, evaluated by the node serving the api. |
| `configAs "path" "section.option" "node"` | The same, as another node evaluates it: [scoped](apps.design.scoping.md) values and [references](apps.design.references.md) differ from a node to the other. |

```
{{ config "cluster" "cluster.name" }}
{{ config "prod/svc/web" "DEFAULT.nodes" }}
{{ configAs "prod/svc/web" "ip#1.ipname" "node2" }}
```

### Objects

| Function | Returns |
| --- | --- |
| `objects ["selector"]` | The objects selected, all of them with no selector. |
| `objectStatus "path"` | One object. An error when missing. |
| `objectExists "path"` | True when the object has a status. |
| `avail "path"` | The availability of the object, as `up`, `down`, `warn`. An error when missing. |
| `availOr "path" "default"` | The availability, the default when missing. |

An object has the fields `.path`, `.name`, `.namespace`, `.kind`, `.avail`,
`.overall`, `.frozen`, `.provisioned`, `.orchestrate`, `.topology`, `.scope`,
`.placement_state`, `.placement_policy`, `.priority`, `.up_instances_count`,
and `.flex` for the flex ones.

### Instances and resources

| Function | Returns |
| --- | --- |
| `instances ["selector"]` | The instances of the objects selected, one per node. |
| `instanceStatus "path" "node"` | One instance. An error when missing. |
| `resources ["selector"] ["rid pattern"]` | The resources of the instances, of the ids matching the pattern if one is given. |
| `ips ["selector"]` | The ip resources. |
| `disks ["selector"]` | The disk resources. |
| `apps ["selector"]` | The app resources. |
| `resinfo "path" "rid" "key" ["node"]` | A value of the [resource info](apps.operate.info.md) of a resource, on the node serving the api when none is given. |

An instance has the fields `.path`, `.name`, `.namespace`, `.kind`, `.node`,
`.avail`, `.overall`, `.provisioned`, `.frozen_at`, `.last_started_at`,
`.stopped_at`, `.app`, `.env`, `.labels`, `.scope`, and its `.monitor`, with
`.monitor.state`, `.monitor.local_expect`, `.monitor.global_expect`,
`.monitor.is_leader` and `.monitor.is_ha_leader`.

A resource has the fields `.path`, `.name`, `.namespace`, `.kind`, `.node`,
`.rid`, `.type`, `.label`, `.status`, `.provisioned` and `.info`. An ip
resource adds `.ipaddr`, `.dev`, `.netmask`, `.hostname` and `.expose`.

### Nodes and networks

| Function | Returns |
| --- | --- |
| `nodes ["selector"]` | The nodes: all of them, or those of name patterns and `label=value`, comma separated. |
| `nodeLabel "node" "name"` | The value of a label of a node, empty when the node has no such label. |
| `networks ["name pattern"]` | The [networks](configure.networks.md) of the nodes, one per network and per node. |

A node has the fields `.name`, `.labels`, `.env`, `.agent`, `.booted_at`,
`.frozen_at`, `.is_leader` and `.is_overloaded`.

A network has the fields `.name`, `.node`, `.type`, `.network`, `.dev`,
`.subnet`, and the `.peers` of a routed bridge, each with `.nodename`,
`.subnet`, `.local`, `.remote`, `.tunnel`, `.tunnel_mode` and `.via`.

### Selectors

A selector of objects is made of path patterns, as `prod/svc/web*`, joined by
`,` (or), `+` (and) and `!` (not):

```
{{ range ips "prod/svc/web*,prod/svc/api" }}
{{ range instances "prod/svc/*+!prod/svc/batch*" }}
```

A term naming an object that does not exist selects none, and its negation
all.

> **Note:** a range with no selector, as `{{ range ips }}`, follows the events
> of every object of the cluster. On a large cluster, a selector keeps the
> watcher to what it needs.

### Fields

The fields are named as the api names them, in snake case. `toJSON` shows all
those of an item, which is the way to find one:

```
{{ range ips "prod/svc/web" }}{{ toJSON . }}
{{ end }}
```

### Helpers

| | |
| --- | --- |
| Strings | `contains` `hasPrefix` `hasSuffix` `lower` `upper` `trim` `trimPrefix` `trimSuffix` `replace` `quote` `indent` `nindent` `default` |
| Lists | `split` `fields` `join` `sortAlpha` |
| Encodings | `toJSON` `fromJSON` `toYAML` `b64enc` `b64dec` `sha256sum` |
| Matching | `reMatch` `fnMatch` |

None reads the environment or runs a command. The actions and functions of
the [Go templates](https://pkg.go.dev/text/template), as `if`, `range`,
`with`, `eq`, `and`, `index`, `printf`, are there too.

## Grants

A template reads what its user may read:

| Read | Role |
| --- | --- |
| The cluster data, the keywords, the `cfg` keys, the key names | `guest` on the namespace |
| The `sec` keys | `secreader` on the namespace, with `guest` |

The `secreader` role reads the keys of the `sec` objects of a namespace and
nothing else. It is the one to give a renderer rather than `admin`, which
reads them too, and writes every object of the namespace:

```bash
om system/usr/lb1 create --kw grant="guest:prod secreader:prod"
```

A render refused says which role is missing:

    reading a sec key needs the secreader or the admin role on its namespace

A file rendered from a `sec` key holds a secret. The command warns when the
`--mode` of such a file lets others than its owner read it:

    warning: /etc/app/prod.env holds sec keys, and its mode 0644 lets others than its owner read it

## Debug

`--debug` logs the events subscribed, the reads changed and the events
leading to each render, and the api calls. It never logs the values they
return, so the log of a template reading secrets holds none.

    template: debug: api: GET /api/cluster/status: 810804 bytes in 16ms, error: <nil>

## Examples

### A hosts file of the up ip addresses

```
{{- $cluster := config "cluster" "cluster.name" -}}
# Managed by ox template. Do not edit.
{{- range ips }}
{{- if and .ipaddr (eq .status "up") }}
{{ printf "%-40s" .ipaddr }} {{ .name }}.{{ .namespace }}.svc.{{ $cluster }} {{ .node }}.{{ .name }}.{{ .namespace }}.svc.{{ $cluster }}
{{- end }}
{{- end }}
```

```bash
ox template --in hosts.tpl --out /etc/hosts.cluster --mode 0644 --watch
```

    # Managed by ox template. Do not edit.
    172.10.8.151                             docker1.root.svc.dev1 node1.docker1.root.svc.dev1
    172.10.9.151                             docker1.root.svc.dev1 node2.docker1.root.svc.dev1

### The backends of a load balancer

The up instances of a service, haproxy reloaded when one starts or stops:

```
backend web
    balance roundrobin
{{- range ips "prod/svc/web" }}
{{- if eq .status "up" }}
    server {{ .node }}-{{ .rid }} {{ .ipaddr }}:8080 check
{{- end }}
{{- end }}
```

```bash
ox template --in haproxy.cfg.tpl --out /etc/haproxy/haproxy.cfg --watch \
  --reload-command /usr/local/bin/haproxy-reload
```

### A fallback while a service is down

`availOr` answers for a service that is not up, and for one that does not
exist yet:

```
backend db
{{- if eq (availOr "prod/svc/db" "down") "up" }}
    server db1 {{ key "prod/cfg/db" "host" }}:5432 check
{{- else }}
    server maint 127.0.0.1:8081
{{- end }}
```

### The nodes, as Prometheus targets

A `file_sd` target list, with a node label as a target label:

```
[
{{- range $i, $n := nodes }}{{ if $i }},{{ end }}
  {"targets": ["{{ $n.name }}:9100"], "labels": {"rack": "{{ index $n.labels "rack" | default "none" }}"}}
{{- end }}
]
```

> ➡️ See Also
> * [Cluster API Client](configure.client.md) for the contexts `ox` connects with.
> * [Access Control](configure.rbac.md) for the roles and the grants.
> * [Configs and Secrets](apps.design.datastores.md) for the datastores, and the templates the agent renders at install.
> * [Events](internals.daemon.events.md) for the events a watch follows.
