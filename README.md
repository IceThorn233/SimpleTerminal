# st - ~~simple~~ terminal

st is a ~~simple~~ terminal emulator for X which sucks less.

## Requirements

* `Freetype2`
* `Fontconfig`
* `Harfbuzz`
* `Imlib2`
* `Zlib`

`ArchLinux`  

``` sh
# pacman -S freetype2 fontconfig zlib-ng-compat harfbuzz imlib2 util-linux
```

`Debian`

```sh
apt install ...
```

## Installtion

### Configure and build

``` sh
cmake -S. -Bbuild -G 'Ninja Multi-Config'
cmake --build build --config Release
```

### Patches

* [Alpha](https://st.suckless.org/patches/alpha/)
* [AnySize](https://st.suckless.org/patches/anysize/)
* [Boxdraw](https://st.suckless.org/patches/boxdraw/)
* [ExternalPipe](https://st.suckless.org/patches/externalpipe/)
* [Font2](https://st.suckless.org/patches/font2/)
* [FixKeyboardInput](https://st.suckless.org/patches/fix_keyboard_input/)
* [Csi](https://st.suckless.org/patches/csi_22_23/)
* [KittyProtocol](https://st.suckless.org/patches/kitty-graphics-protocol/)
* [Ligatures](https://st.suckless.org/patches/ligatures/)
* [GlyphWideSupport](https://st.suckless.org/patches/glyph_wide_support/)
* [Clipboard](https://st.suckless.org/patches/clipboard/)
* [HideCursor](https://st.suckless.org/patches/hidecursor/)

### Install

Require root
```
cmake --install build --config Release --prefix /usr/local
```

``` sh
cmake --install build --config Release --prefix "${HOME}/.local"
```
