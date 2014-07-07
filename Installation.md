## Words of Caution
Please only use this on a clean machine, because the scripts will destroy all stored emails and databases on the machine!

We work with CentOS. The scripts might work on Debian too, but we don't test it that much. Github pull requests are welcome...

## Kolab 3.2 Vanilla installation
So for Kolab 3.2 on CentOS6, do this:
````
curl -L https://github.com/TBits/KolabScripts/archive/Kolab3.2.tar.gz -O KolabScripts3.2.tar.gz
tar xzf KolabScripts3.2.tar.gz
cd KolabScripts-Kolab3.2/kolab
./reinstall.sh
````

Now you have a clean vanilla installation of Kolab 3.2.

## Running Kolab setup
You can use the default `setup-kolab` command.

Alternatively, if you want to do a silent installation of Kolab without user interaction, do this:
````
./initSetupKolabPatches.sh
echo 2 | setup-kolab --default --timezone=Europe/Brussels --directory-manager-pwd=test
````
## Applying patches
For the TBits patches for multi domain and ISP setup, please run the following scripts.

Attention: please read through the scripts and find out if they do what you want them to do for your setup!

````
./initSSL.sh
./initRoundcubePlugins.sh
./initMultiDomain.sh
./initMailForward.sh
./initMailCatchall.sh
./initTBitsISP.sh
````

Also have a look at [initTBitsCustomizationsDE.sh](https://github.com/TBits/KolabScripts/blob/Kolab3.2/kolab/initTBitsCustomizationsDE.sh), perhaps there are some useful customizations for you as well.

For more information about the scripts, have a look at [Modifications of Kolab for ISPs](Modifications of Kolab for ISPs).


