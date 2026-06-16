
# TODO

- [ ] Add to `templates/ddns_update_stub.j2`
```shell
PYTHONUTF8=1; export PYTHONUTF8
PYTHONIOENCODING=utf8; export PYTHONIOENCODING
LC_ALL=C.UTF-8; export LC_ALL
```

- [ ] make mention of this fix in the `README.md` and possibly Issue #2
- [x] add project wiki as git submodule at `wiki.git`
- [x] fix `__gitversion__` when package is not in *development* mode
- [ ] add the following on top of all project `.py` source files:

```shell
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
```

