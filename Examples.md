# LDAP

* [ldapsearch](https://docs.ldap.com/ldap-sdk/docs/tool-usages/ldapsearch.html) documentation

## [ldap-spn](): Find Account by SPN

`SPN = serviceclass "/" hostname [":"port] ["/" servicename]`

* arg1: [service class](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-kile/04033bd5-913c-4c78-a398-b549b09e65d9)
  * [Here](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2003/cc772815(v=ws.10)#service-principal-names) is a list of recognized service classes
* arg2: hostname

```bash
ldapsearch -D dimi@dc.local -W -H ldap://dc.local:3268 "(servicePrincipalName={{.arg1}}/{{.arg2}})"
```
# Docker

## [get-image](): Pull image from registry

The following block configures mdx so that it stops execution of code blocks, when one fails.

```mdx
config:
    on-error: fail
```
Download docker image from [hub.docker.com](https://hub.docker.com/_/alpine).

Run the following code block using `mdx get-image`.

```sh
docker pull alpine
```

## [run](get-image): Run command in a new container

This command defines da dependency: `[run](get-image)`. `get-image` (see above). `mdx run` will first run get-image and then the code block below.

Create and run a new container from **an image**

* `-ti`: `--tty`, `--interactive`

Note: `-ti` does not work with mdx, because we have no tty.

```sh
docker container run alpine sh -c "echo \"hello world!\""
```


# Python
## [venv-shebang](): Shebang support

```
#!/home/dim0x69/.venv/bin/python
import sys
print(sys.executable)
```

`mdx venv-shebang` will print out `/home/dim0x69/.venv/bin/python`
