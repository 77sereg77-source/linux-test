# Linux Permissions & ACL

## 1. File permissions

Linux uses three permission categories:

- Owner
- Group
- Others

Permission types:

- r (read) = 4
- w (write) = 2
- x (execute) = 1

## 2. chmod

Practiced changing file permissions:

- chmod 644 test.txt
- chmod 600 test.txt
- chmod 400 test.txt

Verified permissions with ls -l and stat.

## 3. Linux users

Created a new user:

- tester

Verified user information with:

- id tester
- getent passwd tester
- whoami
- pwd

## 4. Linux groups

Created a group:

- developers

Added tester to the group:

- usermod -aG developers tester

Verified group membership with id tester.

## 5. ACL

Practiced Access Control Lists:

- getfacl
- setfacl

Granted tester read access to test.txt.

Granted developers read and write access.

## 6. Default ACL

Configured default ACL on shared-project directory.

Created inherited.txt and verified that default permissions were inherited.

## 7. Practical verification

Confirmed that:

- tester could read a file with assigned ACL permissions.
- tester could not write to a file without write permission.
- tester could create and modify files in the shared dir
ectory.

## 8. Commands practiced

chmod, ls, stat, id, getent, useradd, usermod,
groupadd, su, getfacl, setfacl, mkdir, touch, cat, echo.

## Status

Completed practical Linux permissions and ACL exercises.
