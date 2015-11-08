Advanced Configuration
====

## Meta Variables

You can specify options by writing `meta` variables in the menu level, or command level.

| Option            | Type      | Description                           |
|:---               |:---       |:---                                   |
| work_dir          | String    | Path to the working directory         |
| env               | dict      | Environment variables                 |
| lock              | boolean   | Enables duplicate check               |

Note: If `lock` option is enabled, process information is stored under the directory `~/.easy-menu/pid`.

[example](https://github.com/mogproject/easy-menu/blob/master/tests/resources/with_command_env.yml):
```
Main Menu:
  - menu 1:
    - echo $ENV1 $ENV2 $ENV3:            # command level setting
                                         # (Don't miss the trailing colon!)
        work_dir: /path/to/work2         # work_dir will be overwritten
        env:                             # env will be merged with parent's
          ENV1: VAL9
          ENV3: VAL3
        lock: yes                        # if already running, warn it
    - echo $ENV1 $ENV2
  - Sub Menu:
    - menu 2: echo $ENV1 $ENV2 $ENV4
    - menu 3:
      - echo $ENV1 $ENV2 $ENV3 $ENV4:    # command level setting
          env:
            ENV3: VAL7
      - echo $ENV1 $ENV2 $ENV3 $ENV4     # settings are individual to each command
    meta:                                # sub menu level setting
      env:
        ENV2: VAL8
        ENV4: VAL4
      lock: yes
meta:                                    # root menu level (global) setting
  work_dir: /path/to/work
  env:
    ENV1: VAL1
    ENV2: VAL2
```

## Template Menu

You can write [jinja2](http://jinja.pocoo.org/) template notation by default.

[example](https://github.com/mogproject/easy-menu/blob/master/tests/resources/with_template.yml):
```
{% set cmd = 'echo' %}
---
Main Menu:
{% for i in [1, 2, 3] %}
  - Menu {{ i }}: {{ cmd }} {{ i }}
{% endfor %}
```

## Eval Caching

You can specify `cache` option to `eval` section. Set time to preserve command result in seconds.
If you want to clear cache explicitly, use `--clear-cache` option for the command line option.

Note: Cache files are stored under the directory `~/.easy-menu/eval`.

[example](https://github.com/mogproject/easy-menu/blob/master/tests/resources/with_dynamic_cache.yml):
```
---
Main Menu:
  - Menu 1: echo 1
  - eval: "echo '{\"Sub Menu\": [{\"Menu 2\": \"echo 2\"}, {\"Menu 3\": \"echo 3\"}]}'"
    cache: 3600    # time to preserve cache in SECONDS
```
