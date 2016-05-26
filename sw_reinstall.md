# Software Re-Installation
&#8962; [**Home**](https://github.com/roadnarrows-robotics/pan_tilt/wiki)<br>
&#8678; [**Back**](https://github.com/roadnarrows-robotics/pan_tilt/wiki/Installation)<br>

## RoadNarrows SDK Repository
### &#9654; 0. Verify RoadNarrows SDK repository sources
Test if SDKs need to be re-installed.
```bash
cat /etc/apt/sources.list.d/rnr.sources.list
```
If the contents point to repositories at `http://distro.roadnarrows.com`
then no SDK re-installation is required.

If the contents of the file point to repositories at
`http://roadnarrows.com/distro/...`
then an uninstall and install of the RoadNarrows SDK packages are required. 

If there is no file, skip step 1.

### &#9654; 1. Remove the old installed RNR SDKs
```bash
sudo apt-get remove rnr-*-dev
sudo apt-get autoremove
```

### &#9654; 2. Setup your keys
```bash
wget -O - http://distro.roadnarrows.com/distro.roadnarrows.key | sudo apt-key add -
```

### &#9654; 3. Setup your sources.list

#### &#10143; 3.1 Stable repository

``` bash
sudo sh -c "echo 'deb [arch=armhf] http://distro.roadnarrows.com/repo-stable trusty main' > /etc/apt/sources.list.d/rnr.sources.list" 
```

#### &#10143; 3.2 Unstable repository (not recommended)

``` bash
sudo sh -c "echo 'deb [arch=armhf] http://distro.roadnarrows.com/repo trusty unstable' > /etc/apt/sources.list.d/rnr.sources.list" 
```

### &#9654; 4. Resynchronize package index files
Update apt cache.
``` bash
sudo apt-get update
```

### &#9654; 5. Install RNR SDKs
Install the required RoadNarrows packages.
``` bash
sudo apt-get install rnr-pantilt-dev rnr-peripherals-dev
```
