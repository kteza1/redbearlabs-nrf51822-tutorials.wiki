* Get nRF51 SDK --> http://www.nordicsemi.com/eng/Products/Bluetooth-Smart-Bluetooth-low-energy/nRF51-SDK (using v8.x.x for this example) (extract this zip)

* Get gnu tools for arm embedded processors --> https://launchpad.net/gcc-arm-embedded/+download (extract this zip) [**Update: This is also available inside the sdk. Maybe no need to download**]

* Modify the Makefile present in sdk folder 

```
/Users/ravitejareddy/Desktop/nrf51822_development/nRF51_SDK_8.1.0_b6ed55f/components/toolchain/gcc/Makefile.posix
```

Change the toolchain path to folder downloaded in step 2

```
GNU_INSTALL_ROOT := /Users/ravitejareddy/Desktop/nrf51822_development/gcc-arm-none-eabi-4_9-2015q1
```

* Get srec_cat command to combine softdevice and the application into a single hex

```
brew install srecord
```

* Get HRS example hex. Below hex is working for me

```
/Users/ravitejareddy/Desktop/nrf51822_development/nRF51_SDK_8.1.0_b6ed55f/examples/dfu/ble_dfu_send_hex/test_images_update/dfu_test_app_hrm_s110.hex
```

Hex generated in _build by executing `make` in below path isn't working (single as well as combination with softdevice) [**Update: This will work. Check `Hardware incompatibility` section in wiki pages**]

```
1. /Users/ravitejareddy/Google\ Drive/nrf51822_development/nRF51_SDK_8.1.0_b6ed55f/examples/ble_peripheral/ble_app_hrs/pca10028/s110/armgcc/_build/nrf51422_xxac_s110.hex

2. /Users/ravitejareddy/Google\ Drive/nrf51822_development/nRF51_SDK_8.1.0_b6ed55f/examples/ble_peripheral/ble_app_hrs/pca10028/s110_with_dfu/armgcc/_build/nrf51422_xxac_s110.hex

3. /Users/ravitejareddy/Google\ Drive/nrf51822_development/nRF51_SDK_8.1.0_b6ed55f/examples/ble_peripheral/ble_app_beacon/pca10028/s110/armgcc/_build/nrf51422_xxac_s110.hex 
```

* Combine the softdevice hex with application hex

```
srec_cat ~/Desktop/nrf51822_development/s110_nrf51_8.0.0/s110_nrf51_8.0.0_softdevice.hex -intel /Users/ravitejareddy/Google\ Drive/nrf51822_development/nRF51_SDK_8.1.0_b6ed55f/examples/dfu/ble_dfu_send_hex/test_images_update/dfu_test_app_hrm_s110.hex  -intel -o hrs_full.hex -intel --line-length=44
```

This generates `hrs_full.hex`

* Drag and drop the above hex in 'MBED' volume which is mounted when you plugin the board

**UPDATE**: Just the hex in step 5 is also working. No need to merge with softdevice everytime. 

REFERENCES:

1. http://redbearlab.com/nrf51822-sdk/

2. https://devzone.nordicsemi.com/tutorials/7/development-with-gcc-and-eclipse/