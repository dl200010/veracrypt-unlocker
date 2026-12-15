# Why
Use the veracrypt CLI tool to mount configured volumes, prompting for passphrases

# What does it do

* Mounts the configured volumes in boot, so they are available when everything else comes up
* Asks for passphrase for the volumes, one if all are using the same, or individually

# What does it NOT do

* Create new VeraCrypt volumes
* Use password + keyfile to unlock

# Dependencies

* app-crypt/veracrypt

# How to Use

* Emerge the dependencies above.
* Edit /etc/conf.d/veracrypt-unlocker
* Run: rc-update add veracrypt-unlocker boot
* Reboot
* Edit /etc/fstab to add all volumes using UUIDs

# Author

* Chris Dangerfield
* e-mail: dl200010@gmail.com

# License

----------------------------------------------------------------------------

   Copyright 2019 Christopher Dangerfield <DL200010@gmail.com>

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.

----------------------------------------------------------------------------
