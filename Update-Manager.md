# Update Manager

[UpdateManager](https://github.com/CESNET/NERD/blob/master/NERDd/core/update_manager.py) is the central component of the NERD daemon, controlling data flow between modules.

It processes _update reuqests_ issued by modules (by calling `UpdateManager.update()` method), loads records from database, applies the requested changes, and calls handler functions registered to these changes.

_TODO: More detailed description._

Basic functionality of the main processing function is outlined on the following diagram:

<img src="https://github.com/CESNET/NERD/raw/master/doc/um_alg_simple.png" width="800px" alt="UpdateManager algorithm - simple">

_Note: This is a simplified version describing the basic operation. In reality, there are several details that make it more complicated. Diagram of the complete algorithm can be found [here](https://github.com/CESNET/NERD/raw/master/doc/um_alg_full.png)._