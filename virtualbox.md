## Making vpn dns work with virtualbox

```
C:> "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" list vms
... # Some output, grab the uuid
C:> "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" modifyvm $THAT_UUID --natdnshostresolver1 on
```