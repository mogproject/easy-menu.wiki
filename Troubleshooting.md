Troubleshooting
====

### Package version conflict

- Timing: install, testing
- Message:
```
pkg_resources.VersionConflict: (mock 1.3.0 (/path/to/site-packages), Requirement.parse('mock==1.0.1'))
```
- How to fix:
```
pip uninstall mock
```