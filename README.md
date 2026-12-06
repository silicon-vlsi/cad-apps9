# cad-apps9
Scripts, modulefiles, etc .. for the Advanced VLSI Lab CAD 

# Rocky 9 installation

## Migrating Files

```bash
rsync -aHAXS --numeric-ids --filter='-x security.selinux' \
  root@oldhost:/home/jdoe/ /home/nfs1/jdoe/
restorecon -R /home/nfs1/jdoe
```

## VNC Server

```bash
dnf install tigervnc-server

# /etc/tigervnc/vncserver.users
:1=username

# ~/.config/tigervnc/config
# Check /usr/share/xsessions/ for installed desktops eg. gnome, xfce
session=xfce
geometry=1920x1080

# ~/.config/tigervnc/passwd
vncpasswd

#open port in firewall
firewall-cmd --permanent --add-port=5901/tcp
firewall-cmd --reload

# startup
systemctl enable --now vncserver@:1.service

# For status/restart
# systemctl status/restart vncserver@:1.service

```

## QUOTAS

```bash
## /etc/fstab
/dev/mapper/rl-home_nfs1 /home/nfs1  xfs defaults,uquota,pquota  0 0
/dev/mapper/rl-home_nfs2 /home/nfs2  xfs defaults,uquota,pquota  0 0

umount /home/nfs1
umount /home/nfs2

mount -a

## Set default quotas but it doesn't apply to existing users
sudo xfs_quota -x -c 'limit -u bsoft=4g bhard=5g -d' /home/nfs1
sudo xfs_quota -x -c 'limit -u bsoft=4g bhard=5g -d' /home/nfs2

## Dry run Script to find users with zero limit
xfs_quota -x -c 'report -ubN' /home/nfs1 \
 | awk '$1!="root" && $3==0 && $4==0 {sub(/^#/,"",$1); print $1}' \
 | while read u; do echo "$u"; done

## Script to set explicit limit for those users
xfs_quota -x -c 'report -ubN' /home/nfs1 \
 | awk '$1!="root" && $3==0 && $4==0 {sub(/^#/,"",$1); print $1}' \
 | while read u; do
     xfs_quota -x -c "limit -u bsoft=4g bhard=5g $u" /home/nfs1
   done
## Do the same for other mounts eg. /home/nfs2

## For Project Quotas eg. /home/nfs1/projects/NEUMANN

## Entry in /etc/projects
#05:/home/nfs1/projects/NEUMANN
## Entry in /etc/projid
#neumann:05

#`project -s` project -s tags every existing file and subdirectory and sets the inherit flag, so files created later count against the project automatically. 
xfs_quota -x -c 'project -s neumann' /home/nfs1

#Writes fail with "Disk quota exceeded" at bhard; bsoft only triggers a warning after a grace period. To limit the number of files as well, add isoft=/ihard=
xfs_quota -x -c 'limit -p bsoft=45g bhard=55g  neumann' /home/nfs1

## To see usage report
xfs_quota -x -c 'report -p -h' /home/nfs1
```

## FreeIPA: OpenLDAP and Kerberos

### Installing the IPA Server

- This FreeIPA will own the DNS `vlsi.silicon.ac.in` .

```bash
dnf -y install ipa-server ipa-server-dns
firewall-cmd --permanent --add-service={freeipa-4,dns,ntp}
firewall-cmd --reload

# With integrated DNS:
ipa-server-install \
  --realm VLSI.SILICON.AC.IN --domain lab.example.ac.in \
  --hostname srv01.vlsi.silicon.ac.in \
  --setup-dns --forwarder 10.0.0.2 --auto-reverse \
  --idstart 200000 --idmax 299999 \
  --mkhomedir
# Without integrated DNS: drop the --setup-dns/--forwarder/--auto-reverse options,
# NOTE: instead of --forwarder 10.0.0.2, use --auto-forwarder os it piall that is available 
# then run:  ipa dns-update-system-records --dry-run   and hand the output to campus IT.
```

- `firewall-cmd --list-services` shoul list `freeipa-4 dns ntp` which opens ports:
  - TCP : 80, 443: HTTP/HTTPS; 389, 636: LDAP/LDAPS ; 88, 464: kerberos ; 53: bind
  - UDP : 88, 464: kerberos ; 53: bind ; 123: ntp 
- You can now obtain a kerberos ticket using the command: `kinit admin` This ticket will allow you to use the IPA tools (e.g., ipa user-add) and the web user interface.
  - Be sure to back up the CA certificates stored in `/root/cacert.p12` These files are required to create replicas. The password for these files is the Directory Manager password.  Set `--idstart` above your highest NIS UID so new IPA accounts never collide with imported ones. Then verify:

```bash
kinit admin
ipa user-find admin
ipactl status
```

- The web UI is at `https://srv01.lab.example.ac.in/ipa/ui/`. **FIXME** 


### Import NIS groups and users, keeping IDs

- Enable migration mode so existing password hashes are accepted
  - `ipa config-mod --enable-migration=TRUE`
- Import groups, then users, from the Phase 0 files. Review the generated script before running it:

```bash
cd /backup/nis
# groups: name:x:gid:members
awk -F: '$3>=1000 && $3<60000 {printf "ipa group-add %s --gid=%s\n",$1,$3}' group > import.sh
# users: join passwd with shadow to carry the hash
awk -F: 'NR==FNR{h[$1]=$2;next} $3>=1000 && $3<60000 {
  split($5,g,","); n=g[1]; split(n,p," "); f=p[1]; l=(p[2]?p[2]:$1); if(f=="")f=$1;
  printf "ipa user-add %s --first=\"%s\" --last=\"%s\" --uid=%s --gidnumber=%s --homedir=%s --shell=%s --noprivate --setattr userpassword=\x27{crypt}%s\x27\n",
    $1,f,l,$3,$4,$6,$7,h[$1]}' shadow passwd >> import.sh
# group memberships
awk -F: '$3>=1000 && $3<60000 && $4!="" {n=split($4,m,","); for(i=1;i<=n;i++) printf "ipa group-add-member %s --users=%s\n",$1,m[i]}' group >> import.sh
less import.sh && bash import.sh 2>&1 | tee import.log
```

- Each user's Kerberos keys are created the first time they log in with their old password through SSSD (or at `https://srv01.vlsi.silicon.ac.in/ipa/migration/`). Once everyone has logged in, turn migration mode off: `ipa config-mod --enable-migration=FALSE`

- If the NIS hashes are old DES/MD5 crypt, skip the `--setattr` part and instead set a temporary password per user (`ipa passwd <user>`); they must change it at first login.

### Sudo, hosts and policy

- `ipa pwpolicy-mod --minlength=7 --maxlife=999` Password policy

Following were suggested by Claude but not implemented yet.

```bash
ipa group-add eda-admins --desc="Lab sysadmins"
ipa group-add-member eda-admins --users=youruser
ipa sudorule-add admins-all --hostcat=all --cmdcat=all --runasusercat=all
ipa sudorule-add-user admins-all --groups=eda-admins
```

- An admin group (`ipa group-add eda-admins, group-add-member`) This creates one group in IPA for the people who administer the lab machines. Its only job is to be the target of the sudo rule below.

- A central sudo rule (ipa sudorule-add admins-all ...) This gives everyone in eda-admins full sudo on every enrolled host. The three --...cat=all options mean all hosts, all commands, and running as any user.

- Without it, sudo comes only from each machine's local `/etc/sudoers`. That works, but you have to edit every client by hand, and an IPA user like srout has no sudo anywhere unless you add them locally.  With it, you add or remove an admin once (ipa group-add-member / group-remove-member), and the change reaches all clients through SSSD. Revoking access when someone leaves is a single command.

- It's not needed for kinit admin or ipa commands, which use IPA's own permissions, not sudo. It's also not needed for your local admin account (UID 1900), which already has sudo through the wheel group.

### Automount maps

**NOTE** Following automount sugesstion was skipped.

```bash
ipa automountmap-add default auto.home
ipa automountkey-add default auto.master --key=/home  --info=auto.home
ipa automountkey-add default auto.home   --key='*' \
  --info='-fstype=nfs4,rw,soft srv01.lab.example.ac.in:/home/&'
ipa automountmap-add default auto.tools
ipa automountkey-add default auto.master --key=/tools --info=auto.tools
ipa automountkey-add default auto.tools  --key='*' \
  --info='-fstype=nfs4,ro srv01.lab.example.ac.in:/export/tools/&'
```

- Will use `/etc/fstab` eg.

```bash
srv01.vlsi.silicon.ac.in:/home/nfs1  /home/nfs1  nfs4  rw,hard,_netdev  0 0
srv01.vlsi.silicon.ac.in:/home/nfs2  /home/nfs2  nfs4  rw,hard,_netdev  0 0
srv01.vlsi.silicon.ac.in:/export/tools  /tools  nfs4  ro,_netdev  0 0
```

**NOTE** our volume names are different so rename accordingly. `_netdev` waits for the network to come up before mounting. This should help with system hanging when there is a network issue.

- And skip `ipa-client-automount -U` on clients.

### Enrolling clients

- Rocky/Alma clients:

```bash
dnf -y install ipa-client
ipa-client-install --domain vlsi.silicon.ac.in --server srv01.vlsi.silicon.ac.in --mkhomedir -U -p admin
## ipa-client-automount -U ## SKIP THIS 
```

- CentOS 7 clients still in service: 
  - first `systemctl disable --now ypbind`, then 
  - `yum -y install ipa-client` and then
  - echo <ipa-admin-pwd> | ipa-client-install --domain vlsi.silicon.ac.in --server srv01.vlsi.silicon.ac.in --mkhomedir -U -p admin

- Ubuntu/Debian clients: `apt install freeipa-client`, then `ipa-client-install --mkhomedir`

- Test on a client: `id <user>`, `getent passwd <user>`, log in over SSH, confirm `/home/nfs1/<user>` automounts (Remember this is only if it automounts)


### NFS-4 Client-Server

- `/etc/nsf.conf` :
[nfsd]
vers3=n
vers4=y
vers4.0=y
vers4.1=y
vers4.2=y
threads=16

- Either manually ofr through the following script, uncomment and edit the domain in `/etc/idmapd.conf`
  - `sed -i 's/^#\?Domain = .*/Domain = vlsi.silicon.ac.in/' /etc/idmapd.conf`

- Create/edit `/etc/exports`

```bash

# NFS EXports
/home/nfs1      192.168.11.0/24(rw,async,no_subtree_check,root_squash,sec=sys)
/home/nfs2      192.168.11.0/24(rw,async,no_subtree_check,root_squash,sec=sys)
/CAD1      	192.168.11.0/24(ro,async,no_subtree_check,root_squash,sec=sys)
/CAD2      	192.168.11.0/24(ro,async,no_subtree_check,root_squash,sec=sys)
/PDK1     	192.168.11.0/24(ro,async,no_subtree_check,root_squash,sec=sys)
/PDK2     	192.168.11.0/24(ro,async,no_subtree_check,root_squash,sec=sys)
```

  - `sec-sys` : How users are identified: the server trusts the UID/GID the client sends. This is the classic NFS model and matches how your NIS setup worked. It's simple, but anyone with root on an allowed client can pretend to be any user. `sec=krb5/krb5i/krb5p` use Kerberos tickets instead: authentication, then integrity, then full encryption. The runbook's optional Kerberized NFS step covers that switch

- `systemctl enable --now nfs-server`
- `exportfs -rav`
- `firewall-cmd --permanent --add-service=nfs && firewall-cmd --reload`

**CLIENT SETUP**

- `setsebool -P use_nfs_home_dirs 1` on each client for home dirs over NFS.
- `firewall-cmd --permanent --addport=80/tcp` and also add the following ports:
  - TCP: 88, 389, 464 ; UDP: 464, 123
- `/etc/fstab` :

```bash
srv01:/home/nfs1  /home/nfs1      nfs4     noatime,_netdev      0 0
srv01:/home/nfs2  /home/nfs2      nfs4     noatime,_netdev      0 0
```
