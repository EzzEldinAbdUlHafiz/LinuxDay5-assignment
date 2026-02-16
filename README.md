# LinuxDay5-assignment

1. Create a directory structure in your home folder named webapp-deploy :

mkdir -p webapp-deploy/{config,bin,backup}
cd webapp-deploy/
ls -l

output:
total 12
drwxrwxr-x 2 u1 u1 4096 Feb 16 17:16 backup
drwxrwxr-x 2 u1 u1 4096 Feb 16 17:16 bin
drwxrwxr-x 2 u1 u1 4096 Feb 16 17:16 config

2. Inside ~/webapp-deploy/config/, create a file named app_settings.conf.

touch config/app_settings.conf
ls -l config

output:
total 0
-rw-rw-r-- 1 u1 u1 0 Feb 16 17:19 app_settings.conf

3. Add the following content to it:
DATABASE_HOST=localhost
DATABASE_PORT=3306

echo DATABASE_HOST=localhost > app_settings.conf
echo DATABASE_PORT=3306 >> app_settings.conf
cat app_settings.conf

output:
DATABASE_HOST=localhost
DATABASE_PORT=3306

4. Create a hard link named production_settings.conf inside the ~/webapp-deploy/backup/ directory that points to the original app_settings.conf.

ln app_settings.conf ~/webapp-deploy/backup/production_settings.conf
cd ..
cd backup/
ls -l

output:
total 4
-rw-rw-r-- 2 u1 u1 43 Feb 16 17:23 production_settings.conf

5. Checking the inode numbers of both files. Save the output of the inode verification command to a file named hardlink_proof.txt.

ls -li ~/webapp-deploy/config/app_settings.conf ~/webapp-deploy/backup/production_settings.conf > ~/webapp-deploy/hardlink_proof.txt
cat hardlink_proof.txt

output:
2416412 -rw-rw-r-- 2 u1 u1 43 Feb 16 17:23 /home/u1/webapp-deploy/backup/production_settings.conf
2416412 -rw-rw-r-- 2 u1 u1 43 Feb 16 17:23 /home/u1/webapp-deploy/config/app_settings.conf

6. Create a symbolic link named current_config inside ~/webapp-deploy/bin/ that points to the original ~/webapp-deploy/config/app_settings.conf file.
o Note: Use a relative path for the symlink target.

cd ~/webapp-deploy/bin
ln -s ../config/app_settings.conf current_config
cat current_config

output:
DATABASE_HOST=localhost
DATABASE_PORT=3306

7. Verify the symlink works by displaying the contents of current_config using cat. Append this verification output to a file named symlink_proof.txt.
cat current_config >> ~/webapp-deploy/symlink_proof.txt
cat ~/webapp-deploy/symlink_proof.txt

output:
DATABASE_HOST=localhost
DATABASE_PORT=3306

8. Create a tar archive (uncompressed) named config_backup.tar containing only the contents of the ~/webapp-deploy/config/ directory.
9. Store this archive in the ~/webapp-deploy/backup/ directory.

tar -cvf ~/webapp-deploy/backup/config_backup.tar -C ~/webapp-deploy/config .

output:
./
./app_settings.conf

10. Verify the archive contains the expected files by listing its contents without extracting. Save this listing to a file named archive_contents.txt

tar -tf ~/webapp-deploy/backup/config_backup.tar > ~/webapp-deploy/archive_contents.txt
cat ~/webapp-deploy/archive_contents.txt

output:
./
./app_settings.conf


11. Create a gzip-compressed tar archive webapp_deploy.tar.gz containing all contents of the entire ~/webapp-deploy/ directory (including config, bin, backup, and all files).
12. Store this compressed archive in your home directory (~).


tar -czvf ~/webapp_deploy.tar.gz -C ~ webapp-deploy

output:
webapp-deploy/
webapp-deploy/config/
webapp-deploy/config/app_settings.conf
webapp-deploy/symlink_proof.txt
webapp-deploy/backup/
webapp-deploy/backup/config_backup.tar
webapp-deploy/backup/production_settings.conf
webapp-deploy/hardlink_proof.txt
webapp-deploy/archive_contents.txt
webapp-deploy/bin/
webapp-deploy/bin/current_config

13. Use a single command to display the sizes of both:
o ~/webapp-deploy/backup/config_backup.tar
o ~/webapp-deploy/webapp_deploy.tar.gz (after moving it)
Save this size comparison output to a file named size_comparison.txt

u -h ~/webapp-deploy/backup/config_backup.tar ~/webapp-deploy/webapp_deploy.tar.gz > ~/webapp-dep
loy/size_comparison.txt




tree webapp-deploy/
webapp-deploy/
├── archive_contents.txt
├── backup
│   ├── config_backup.tar
│   └── production_settings.conf
├── bin
│   └── current_config -> ../config/app_settings.conf
├── config
│   └── app_settings.conf
├── hardlink_proof.txt
├── size_comparison.txt
├── symlink_proof.txt
└── webapp_deploy.tar.gz

4 directories, 9 files

# 1. Create a directory structure in your home folder named webapp-deploy :
```bash
mkdir -p webapp-deploy/{config,bin,backup}
cd webapp-deploy/
ls -l
```
```bash
output:
total 12
drwxrwxr-x 2 u1 u1 4096 Feb 16 17:16 backup
drwxrwxr-x 2 u1 u1 4096 Feb 16 17:16 bin
drwxrwxr-x 2 u1 u1 4096 Feb 16 17:16 config
```
# 2. Inside ~/webapp-deploy/config/, create a file named app_settings.conf.
```bash
touch config/app_settings.conf
ls -l config
```
```bash
output:
total 0
-rw-rw-r-- 1 u1 u1 0 Feb 16 17:19 app_settings.conf
```
# 3. Add the following content to it:
DATABASE_HOST=localhost
DATABASE_PORT=3306
```bash
echo DATABASE_HOST=localhost > app_settings.conf
echo DATABASE_PORT=3306 >> app_settings.conf
cat app_settings.conf
```
```bash
output:
DATABASE_HOST=localhost
DATABASE_PORT=3306
```
# 4. Create a hard link named production_settings.conf inside the ~/webapp-deploy/backup/ directory that points to the original app_settings.conf.
```bash
ln app_settings.conf ~/webapp-deploy/backup/production_settings.conf
cd ..
cd backup/
ls -l
```
```bash
output:
total 4
-rw-rw-r-- 2 u1 u1 43 Feb 16 17:23 production_settings.conf
```
# 5. Checking the inode numbers of both files. Save the output of the inode verification command to a file named hardlink_proof.txt.
```bash
ls -li ~/webapp-deploy/config/app_settings.conf ~/webapp-deploy/backup/production_settings.conf > ~/webapp-deploy/hardlink_proof.txt
cat hardlink_proof.txt
```
```bash
output:
2416412 -rw-rw-r-- 2 u1 u1 43 Feb 16 17:23 /home/u1/webapp-deploy/backup/production_settings.conf
2416412 -rw-rw-r-- 2 u1 u1 43 Feb 16 17:23 /home/u1/webapp-deploy/config/app_settings.conf
```
# 6. Create a symbolic link named current_config inside ~/webapp-deploy/bin/ that points to the original ~/webapp-deploy/config/app_settings.conf file.
### o Note: Use a relative path for the symlink target.
```bash
cd ~/webapp-deploy/bin
ln -s ../config/app_settings.conf current_config
cat current_config
```
```bash
output:
DATABASE_HOST=localhost
DATABASE_PORT=3306
```
# 7. Verify the symlink works by displaying the contents of current_config using cat. Append this verification output to a file named symlink_proof.txt.
```bash
cat current_config >> ~/webapp-deploy/symlink_proof.txt
cat ~/webapp-deploy/symlink_proof.txt
```
```bash
output:
DATABASE_HOST=localhost
DATABASE_PORT=3306
```
# 8 & 9. Create a tar archive (uncompressed) named config_backup.tar containing only the contents of the ~/webapp-deploy/config/ directory. Store this archive in the ~/webapp-deploy/backup/ directory.
```bash
tar -cvf ~/webapp-deploy/backup/config_backup.tar -C ~/webapp-deploy/config .
```
```bash
output:
./
./app_settings.conf
```
# 10. Verify the archive contains the expected files by listing its contents without extracting. Save this listing to a file named archive_contents.txt
```bash
tar -tf ~/webapp-deploy/backup/config_backup.tar > ~/webapp-deploy/archive_contents.txt
cat ~/webapp-deploy/archive_contents.txt
```
```bash
output:
./
./app_settings.conf
```
# 11 & 12. Create a gzip-compressed tar archive webapp_deploy.tar.gz containing all contents of the entire ~/webapp-deploy/ directory (including config, bin, backup, and all files). Store this compressed archive in your home directory (~).
```bash
tar -czvf ~/webapp_deploy.tar.gz -C ~ webapp-deploy
```
```bash
output:
webapp-deploy/
webapp-deploy/config/
webapp-deploy/config/app_settings.conf
webapp-deploy/symlink_proof.txt
webapp-deploy/backup/
webapp-deploy/backup/config_backup.tar
webapp-deploy/backup/production_settings.conf
webapp-deploy/hardlink_proof.txt
webapp-deploy/archive_contents.txt
webapp-deploy/bin/
webapp-deploy/bin/current_config
```
# 13. Use a single command to display the sizes of both:
### o ~/webapp-deploy/backup/config_backup.tar
### o ~/webapp-deploy/webapp_deploy.tar.gz (after moving it)
### Save this size comparison output to a file named size_comparison.txt
```bash
u -h ~/webapp-deploy/backup/config_backup.tar ~/webapp-deploy/webapp_deploy.tar.gz > ~/webapp-dep
loy/size_comparison.txt
```


```bash
tree webapp-deploy/
webapp-deploy/
├── archive_contents.txt
├── backup
│   ├── config_backup.tar
│   └── production_settings.conf
├── bin
│   └── current_config -> ../config/app_settings.conf
├── config
│   └── app_settings.conf
├── hardlink_proof.txt
├── size_comparison.txt
├── symlink_proof.txt
└── webapp_deploy.tar.gz
4 directories, 9 files
```
