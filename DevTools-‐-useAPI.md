This parameter determines whether JaxCore-CS will interact with the online API. This is usually required to be set to `True` for things like automatic module updates, announcements and patch-curler.

### Return values
```ini
[1] API connected
[0] API connection encountered an error - usually no internet, the output is logged at bin > debug > err.log
[-1] useAPI flag not enabled
```