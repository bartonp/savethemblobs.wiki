# Usage 
<pre>usage: savefromtu.py [-h] [--save-dir SAVE_DIR] [--overwrite-apple]
                     [--tu-path TU_PATH]

optional arguments:
  -h, --help           show this help message and exit
  --save-dir SAVE_DIR  local dir for saving blobs (default: ~/.shsh)
  --overwrite-apple    overwrite any existing blobs (only from Apple)
  --tu-path TU_PATH    Point to the Tinyumbrella config path (default ~/.tu)</pre>

It uses the device information that is stored in the Tiny Umbrella configuration directory to be able to tell what devices to save the blobs for. This means that it is easy to constantly update hashes on a cron bases without having to update a file.

It expects it to follow the standard TinyUmbrella data structure as found in TinyUmbrella version 9.3.4.

