This applies only to Docker Desktop for Mac ("dd4m"). 

Everything works well except XDebug ("xd"). The issues with xd exist because dd4m does not expose the host from the guest, so xd is not able to reach the host network and can not call back. On a *Linux* host you simply put your local network ip address against the `DOCKER_HOST_IP` environment variable in the app container, but using dd4m you have to use some kind of host address alias.

## Understanding XDebug `php.ini` settings

#### remote_connect_back

When you have `xdebug.remote_connect_back=On` then xd ignores the `xdebug.remote_host` setting. Connecting back will not work in this scenario so make sure it is off. 

#### remote_autostart

If you are not sending `?XDEBUG_SESSION_START=PHPSTORM` (most commonly because browser bookmarklet is not installed or the bookmarklet is misconfigured and does not send `PHPSTORM`) you will find `xdebug.remote_autostart=On` very useful. It will then always try to connect back even if there is no triggering session start variable sent. Note you can simply append `?XDEBUG_SESSION_START=PHPSTORM` to the URL in Postman to debug from there, for instance.

#### remote_host

This is the setting that is causing all the grief.

### Links

* https://xdebug.org/docs/all_settings

## Method 1 - If you use VirtualBox

I happen to have solved XDebug issues in VirtualBox containers on my mac by adding a host-only adapter, and that one persists so I can reuse it for docker as well, using the IP `192.168.99.1` for `DOCKER_HOST_IP`.

This is the relevant entry from my host's `ifconfig`

```
vboxnet0: flags=8843<UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST> mtu 1500
	ether 0a:00:27:00:00:00
	inet 192.168.99.1 netmask 0xffffff00 broadcast 192.168.99.255
```

This is how I configured the guest VM's Settings > Network in VirtualBox, which created `vboxnet0` (see Adapter 2):

#### Adapter 1

| Setting | Value |
|:--|:--|
| Attached to | NAT |

##### > Port forwarding

| Protocol | Host Port | Guest Port |
|:--|:--|:--|
| TCP | 22 | 22 |
| TCP | 80 | 80 |
| TCP | 443 | 443 |

#### Adapter 2

| Setting | Value |
|:--|:--|
| Attached to | Host-only adapter |
| Name | vboxnet0 |

## Method 2 - local loopback

I did not use this method since Method 1 worked for me, but was going to look into it as the most likely solution. These links were gathered when researching this method:

| Topic | Link |
|:--|:--|
| Solution? | https://devilbox.readthedocs.io/en/latest/intermediate/configure-php-xdebug/macos/phpstorm.html#configure-php-xdebug-mac-phpstorm |
| Forum discussion | https://forums.docker.com/t/ip-address-for-xdebug/10460/13 |
| Forum discussion | https://forums.docker.com/t/solved-how-to-setup-xdebug-and-phpstorm/13641/13 |
| Stackoverflow discussion | https://stackoverflow.com/questions/39143814/xdebug-not-working-in-docker-desktop-for-mac |
| Docker-compose networking docs | https://docs.docker.com/compose/networking/ |


## Reference

#### Git repo for base Docker image

https://github.com/rdeleo/common-images#dev

#### Environment variables from `docker-compose.yml` for the `app` container

```
- XDEBUG_ID_KEY=PHPSTORM
- XDEBUG_DEFAULT_ENABLE=0
- XDEBUG_REMOTE_ENABLE=1
- XDEBUG_REMOTE_AUTOSTART=0
- XDEBUG_REMOTE_CONNECT_BACK=0
- XDEBUG_REMOTE_PORT=9000
- XDEBUG_PROFILER_ENABLE=0
- DOCKER_HOST_IP=192.168.99.1
```

#### XDebug Directives from `phpinfo()`

| Directive | Local Value |
|:--|:--|
| xdebug.auto_trace | Off |
| xdebug.cli_color | 0 |
| xdebug.collect_assignments | Off |
| xdebug.collect_includes | On |
| xdebug.collect_params | 0 |
| xdebug.collect_return | Off |
| xdebug.collect_vars | Off |
| xdebug.coverage_enable | On |
| xdebug.default_enable | Off |
| xdebug.dump.COOKIE | no |
| xdebug.dump.ENV | no |
| xdebug.dump.FILES | no |
| xdebug.dump.GET | no |
| xdebug.dump.POST | no |
| xdebug.dump.REQUEST | no |
| xdebug.dump.SERVER | no |
| xdebug.dump.SESSION | no |
| xdebug.dump_globals | On |
| xdebug.dump_once | On |
| xdebug.dump_undefined | Off |
| xdebug.extended_info | On |
| xdebug.file_link_format | no |
| xdebug.filename_format | no |
| xdebug.force_display_errors | Off |
| xdebug.force_error_reporting | 0 |
| xdebug.gc_stats_enable | Off |
| xdebug.gc_stats_output_dir | /tmp |
| xdebug.gc_stats_output_name | gcstats.%p |
| xdebug.halt_level | 0 |
| xdebug.idekey | PHPSTORM |
| xdebug.max_nesting_level | 4096 |
| xdebug.max_stack_frames | -1 |
| xdebug.overload_var_dump | 2 |
| xdebug.profiler_aggregate | Off |
| xdebug.profiler_append | Off |
| xdebug.profiler_enable | Off |
| xdebug.profiler_enable_trigger | Off |
| xdebug.profiler_enable_trigger_value | no |
| xdebug.profiler_output_dir | /tmp |
| xdebug.profiler_output_name | cachegrind.out.%p |
| xdebug.remote_addr_header | no |
| xdebug.remote_autostart | Off |
| xdebug.remote_connect_back | Off |
| xdebug.remote_cookie_expire_time | 3600 |
| xdebug.remote_enable | On |
| xdebug.remote_handler | dbgp |
| xdebug.remote_host | 192.168.99.1 |
| xdebug.remote_log | no |
| xdebug.remote_mode | req |
| xdebug.remote_port | 9000 |
| xdebug.remote_timeout | 200 |
| xdebug.scream | Off |
| xdebug.show_error_trace | Off |
| xdebug.show_exception_trace | Off |
| xdebug.show_local_vars | Off |
| xdebug.show_mem_delta | Off |
| xdebug.trace_enable_trigger | Off |
| xdebug.trace_enable_trigger_value | no |
| xdebug.trace_format | 0 |
| xdebug.trace_options | 0 |
| xdebug.trace_output_dir | /tmp |
| xdebug.trace_output_name | trace.%c |
| xdebug.var_display_max_children | 128 |
| xdebug.var_display_max_data | 512 |
| xdebug.var_display_max_depth | 3 |


