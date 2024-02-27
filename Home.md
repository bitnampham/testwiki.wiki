## Install required software in advance

 * Install Virtual Box https://www.virtualbox.org/  
 * Install Vagrant http://www.vagrantup.com/
 * Install soft Git-Bash https://git-scm.com/downloads (for windows)
> Note for MAC about virtual box and vagrant version
>  - Install Virtual Box https://www.virtualbox.org/ -> plz use the latest version (version 6.1)
>  - Install Vagrant http://www.vagrantup.com/ plz use version 2.2.3 (dowload here https://releases.hashicorp.com/vagrant/2.2.3/ [vagrant_2.2.3_x86_64.dmg])

## Setup vagrant environment from .box file:
### 1. Download .box file
Please download .box from this link:  
https://57.gigafile.nu/1229-h2801f648a5f4b66f7a84fe14808534fd

### 2. Initialize .box file
a. Move to folder contain box file.  
※ For window, open Git Bash at the folder contait box file.
You can right click and choose `Git Bash Here`
https://gyazo.com/7fec94ffa13440b644247ebf22f7043a

b. Run this command:
```
$ vagrant box add php7.1 package-php7.box
```

You can check current box list in your environment using the command below.
```
$ vagrant box list
```

c. Initialize box

```
$ vagrant init php7.1
```

Now, Vagrantfile is generated automatically in the directory.

### 3. Configure Vagrantfile

a. Network configuration

```
$ vi Vagrantfile
```

```
# config.vm.network "private_network", ip: "192.168.33.10"
↓
config.vm.network "private_network", ip: "192.168.33.10"
```
Save and exit

b. Synchronize the source code in local with the code in vagrant

First, you need to delete current code in vagrant.

```
$ vagrant up
```
In case successful, it looks like this https://gyazo.com/bd3123b7b5632ddf3bbd19e9924e2741
```
$ vagrant ssh
$ sudo rm -rf /var/www/html/y_osohshiki
$ exit
```
Then edit Vagrant file again

```
$ vi Vagrantfile
```

```
# config.vm.synced_folder "../data", "/vagrant_data"
↓
config.vm.synced_folder "E:/project/y_osohshiki", "/var/www/html/y_osohshiki"
```
※ "E:/project/y_osohshiki": is path of folder which contain source code in my PC, please use path in your PC correctly.

c. Download source code to your PC:
- Please clone source code from Github and put source in the folder which you configured in above step - in my PC is `E:/project/y_osohshiki`

Reload vagrant

```
$ vagrant reload
```
In case successful, it looks like this https://gyazo.com/7873afdbe07faf2d4ddf15f34f7f7848

### 4. Import database
a. Increase change the maximum upload file size
```
$ vagrant ssh
$ sudo vi /etc/php.ini
```
Modify these values
>upload_max_filesize = 20M  
>post_max_size = 20M  

Restart Apache
```
$ sudo systemctl restart httpd.service
$ exit
```

b. Import database
Access http://192.168.33.10/phpMyAdmin/
ID: root  
PASS: root

- Create a new database, named `y_osohshiki` and collation is `utf8_general_ci`
- Download database from production DB or download from this link https://35.gigafile.nu/1229-db33f79265bcf19232ed988c05f1e0256, then import into `y_osohshiki` database  

c. Run this sql command to update important data:
```
update contact set email=concat('contact', id, '@local.com') where email!='';
update contact_fwh set email=concat('contact', id, '@local.com') where email!='';
update contact_lp set email=concat('contact', id, '@local.com') where email!='';
```

### 5. Configure source code 
a. Modify application\config\development\database.php file:
```
$db['default']['hostname'] = 'localhost';
$db['default']['username'] = 'root';
$db['default']['password'] = 'root';
$db['default']['database'] = 'y_osohshiki';
```  

b. Modify application\config\config.php
Modify at line 29:
```
$config['base_url'] = "http://" . $_SERVER["HTTP_HOST"].'/y_osohshiki'
```
https://gyazo.com/d596386f3ccfd84d3510a6a25aa7ff0e  

Now you can access:  
User side: http://192.168.33.10/y_osohshiki  
CMS: http://192.168.33.10/y_osohshiki/cms  
　　(admin@localhost.com/abcd1234)

※ If you use Mac machine, plz run these commands:
```
$ vagrant ssh
$ cd /var/www/html/y_osohshiki
$ sudo chmod -R 777 application/logs
$ sudo chmod -R 777 application/tmp
$ sudo chmod -R 777 captcha
$ sudo mkdir images/temp
$ sudo chmod -R 777 images
```

That's all!!