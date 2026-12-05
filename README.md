## NixOS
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
