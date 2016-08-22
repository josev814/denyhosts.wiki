login as root
`$ su`

install required software if it's not there already
`# yum install git python-pip -y && pip install -U pip && pip install -U ipaddr`

we'll clone to the tmp directory
`# cd /tmp`

Remove any previous denyhosts clone's from github
`# if [[ -d denyhosts ]]; then rm -rf denyhosts; fi`

Here we're backing up any .conf files that exist for denyhosts in case we want to restore it
`# if [[ -f /etc/denyhosts.conf ]]; then cp -f /etc/denyhosts.conf /etc/denyhosts.conf.bk; fi `

get this repo
`# git clone https://github.com/denyhosts/denyhosts.git `

go into the denyhosts directory
`# cd denyhosts `

install denyhosts
`# python setup.py install `

we're going to install the daemon control to /var/local/denyhosts along with plugins into this directory
`# if [[ ! -d /var/local/denyhosts ]]; then mkdir -p /var/local/denyhosts; fi`

install the daemon-control and make it accessible to root only
`# cp daemon-control-dist /var/local/denyhosts/daemon-control`
`# chmod 700 /var/local/denyhosts/daemon-control`

make the plugin directory
`# if [[ ! -d /var/local/denyhosts/plugins ]]; then mkdir -p /var/local/denyhosts/plugins; fi`

copy all the plugins from the repo to the denyhosts/plugins directory we created
`# cp plugins/* /var/local/denyhosts/plugins/; `

make the plugins that we want to run executable
`# chmod 700 /var/local/denyhosts/plugins/iptablesRemoveIp.sh `
`# chmod +x /var/local/denyhosts/plugins/iptablesRemoveIp.sh `
`# chmod 700 /var/local/denyhosts/plugins/sendToSlack.py`
`# chmod +x /var/local/denyhosts/plugins/sendToSlack.py`

This will install denyhosts.conf to /etc.  
`# cp denyhosts.conf /etc/denyhosts.conf`

This will restore your denyhosts.conf if you already had one.  If there are updates to the config file you may just want to keep the bk file as a reference and update the new .conf file with the settings from it.
`# if [[ -f /etc/denyhosts.conf.bk ]]; then cp -f /etc/denyhosts.conf.bk /etc/denyhosts.conf; fi`

If there is a log file for deny hosts we get the pid of the currently running denyhosts and we terminate the process
`# if [[ -f /var/log/denyhosts ]]; then process=`cat /var/log/denyhosts | grep kill | tail -1 | awk '{ print $10 }'`; kill -TERM ${process}; fi`

Change denyhosts_bin location to /usr/bin/denyhosts.py in this file
`# vi /var/local/denyhosts/daemon-control`

Uncomment SECURE_LOG for "Redhat or Fedora Core:" to set the log file to /var/log/secure, and comment out SECURE_LOG for "Debian and Ubuntu" in this file
`# vi /etc/denyhosts.conf`

Start the daemon
`# /var/local/denyhosts/daemon-control start`

Check the status of the daemon
`# /var/local/denyhosts/daemon-control status`

I haven't gotten status to work in Centos, so I use this
`# ps -ax | grep denyhosts`