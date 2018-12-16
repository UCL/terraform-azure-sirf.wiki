# Remote desktop access to the VM

The virtual machine is running a [Remote Desktop Protocol](https://en.wikipedia.org/wiki/Remote_Desktop_Protocol) (RDP) server of TCP port `3389`. To access the desktop:

1. Start an RDP client on your local machine.
2. Use the IP address or host name of the VM as the `PC name`. 
3. Connect. 
4. You will then be presented with the `xrdp` login screen:
<div>
<img src="imgs/XRDP_login.png" width="50%" ><br/>
</div>

- Select `Xorg` as the session.
- Enter the VM username (default: `sirfuser`).
- Enter the VM password (default: `sirf%1`). _These are the details that were set during the building of the VM_. 
6. You will then be presented with the Ubuntu unity desktop:
<div>
<img src="imgs/ubuntu16_desktop.png" align="centre" width="50%" ><br/>
</div>

## Information
- The sidebar may take a few moments to appear first time. 
- If presented with the Ubuntu login screen, the password is the same as the VM password.
- While the session should persist after disconnection, it is recommended that you save your work beforehand.