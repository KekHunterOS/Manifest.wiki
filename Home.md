Welcome to the mini documentation wiki!
#### Some things to clear out
##### For now i assume u have device, vendor  and kernel tree setted up
* Here u will see what kek addons u can add to lineage_codename.mk
##### Addons
Name               | ~size  | Line to add                                                            | Additional info
------------------:|:------:|:----------------------------------------------------------------------:|:-------
minimal            | ~17MB  | $(call inherit-product, vendor/lineage/config/minimal_kekhunter.mk)           | Includes only nhapps (main and term) with binaries in bin and xbin
kekhunter          | N/A    | $(call inherit-product, vendor/lineage/config/kekhunter.mk)             | Kek with nhapps + some handy apps + binaries in bin and xbin
Linux binaries     | N/A    | $(call inherit-product, vendor/lineage/config/linux_bins.mk)            | Some handy binaries ported from source code itself

### This wiki is work in progress for kek-18.0