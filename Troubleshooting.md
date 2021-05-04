# Troubleshooting guide

### The screens are white
That's a good sign. This means your displays are being initialized and are working but the FreeDeck could not read the config file.
Make sure that:
- the config is on your SD-Card
- your SD-Card is in your FreeDeck
- the SD-Card is formatted as Fat32-MBR.

### The screens show a teared image of what they are supposed to show
That means everything is probably working fine and you just need to adjust the IMG_CACHE_SIZE in the [settings.h](https://github.com/FreeYourStream/freedeck-ino/blob/8f99d6cd5caebf263f4c37d104fbd2da7eac4352/app/settings.h#L16)

### My arduino is getting hot
This can sign that you have a short somewhere on your board, or that the screens are not compatible with the default PCB.