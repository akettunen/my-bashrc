## NixOS <img src="https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fimages.seeklogo.com%2Flogo-png%2F34%2F1%2Fnixos-linux-logo-png_seeklogo-340067.png&f=1&nofb=1&ipt=17c66e238b84e194d6a8d2b0183824ce15b2a9992f2d7e8e72622c19f92f7c4a&ipo=images" width="32" height="32" alt="NixOS-logo">
```
# Oh-My-Posh
eval "$(oh-my-posh-themes init bash --config ~/.config/oh-my-posh-themes/jsom.omp.json)"

# Disable ble.sh message when opening terminal
export BLE_TERM_CACHE_LOG=0

# Load ble.sh for interactive Bash
if [[ $- == *i* ]]; then
 source -- "$(blesh-share)/ble.sh" --attach=none
fi

# Attach ble.sh
[[ ! ${BLE_VERSION-} ]] || ble-attach
```
