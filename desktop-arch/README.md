# Guide to Reproduce this Desktop Arch install
I've had this desktop for 10 years as of 2024, always had Windows. I think it
initially came with Win8 which I eventually upgraded to Win10. Over the years
the HDD on this machine in conjunction with the ever-increasing mammoth 
Windows updates made this computer almost unusable on Windows... Whenever
an update would start, it would grind almost to a halt. Every time I booted
it up I had to wait 15 minutes before I could do any disk operations...
Until someday it stopped booting altogether. It froze on a loading screen. 
I thought the hard drive was toast for sure... I didn't manage to reset it 
to factory settings and for some reason Microsoft's website didn't let me
download a Win10 ISO... So I naturally decided to install Arch Linux, since
I liked it so much on my laptop.

Getting this install to a working condition from bare-bones to actually 
somewhat usable took me 5 days of long hours on the computer... Most of 
the time I just couldn't remember what I had done to make my other Arch 
functional. Having this guide to remember which steps I took for which
aspect of the install will not only hopefully save me tons of time, but also 
provide with a nice record of my Linux adventures.

Prepare for some Linux esoterica!


## Xfce and Chicago95
I opted for a Win95 classic look as opposed to my laptop's WindowMaker.

#### Lain Aya Theme file explorer fix
Text will disappear when selecting an icon in thunar and nemo. Go to 
`~/.themes/Lain-whatever/gtk-3.0/apps/nemo.css` and change the `3.0` in
`background-color: shade(@selected_bg_color, 3.0)` to `1.0`.

#### Disabling gtk overlay scrollbars
Append `export GTK_OVERLAY_SCROLLING=0`to your `~/.xsessionrc` file.

#### Startup and Shutdown sounds
Startup and shutdown sounds seem to be particularly stubborn about not 
working. I did get them working eventually! Don't remember what I did,
although I do think it involved installing sox.


## REAPER and pipewire
Def install pipewire if you want to use a DAW and play audio form other apps
at the same time.

## Vim plugins outside of Plug

## Git And Remote GitHub Repos
Install openssh package. enable/start the ssh-agent.service with systemd. 
It should be a user unit (systemctl --user). Generate a SSH key. 
Run the command `ssh-keygen -t ed25519 -C "your_email@example.com"`, you 
can see your GitHub email by typing `git config user.email`.
Run `eval "$(ssh-agent)"` and then `ssh-add path-to-private-key`. Then add
the public key to GitHub. This should make pushing and pulling from remote
repositories work. If it doesn't, make sure ssh-agent is running and re-run
`eval "$(ssh-agent)"`. If the command returns a pid, this is good and it 
should work.

If it still doesn't work, make sure to have the private key under one of 
GitHub's standard names for private keys (id_rsa for example). GitHub will
sometimes only look for those and will ignore custom names. I have a symlink
in this desk-arch install to a custom named private key file.

## g15daemon for my G15 keyboard
There is a daemon to drive the extra features of the G15 keyboard! I've used
this bad boy for 15 years and I never knew it could draw on the LCD screen 
and save macros.

#### Installation
Make sure libusb. Install libg15 from the AUR.  Then install libg15render 
also from the AUR.
Run the following commands to install and correctly patch g15daemon:
```
git clone https://aur.archlinux.org/g15daemon.git
sed -i "s/depends=('libg15render>=3.0')/depends=('libg15render')/" g15daemon/PKGBUILD
sed -i "s/pkgver=3.0.4/pkgver=3.0.4a/" g15daemon/PKGBUILD
sed -i "s/sha512sums=('4adbb11ca8128bbaff5ad1dee17ddcfcdfca589f7e8a1a264127dd9d5aec39e07e4986a4b78f4199fb7f3e12979fd8d50a851b047b6cb8cfa13410aa59df062a')/sha512sums=('SKIP')/" g15daemon/PKGBUILD
cd g15daemon
makepkg
pacman -U g15daemon-3.0.4a-1-x86_64.tar.zst
```

Why do I need to run all these? Long story short, some drama happened, but 
they should run with no problem. Running g15daemon as root now should
work, but I want to make it boot on startup. Inside the 
`src/src/g15daemon-3.0.4a/contrib/init/` folder there is a sample 
g15daemon.service file. I uncommented the `After=sys-subsystem-usb-g15.device`
line because I want a bit less ambiguousness and copied it under
`/etc/systemd/system/`. Finally I enabled the service.


#### Making the extra keys 

This should make the LCD work, but the extra G keys probably won't 
be recognized by the X server. Even if they do the X server will probably 
assign random garbage functions to them. Install xorg-xmodmap. 
Copy the `contrib/Xmodmap` file to `~/.Xmodmap`.
Run `xmodmap ~/.Xmodmap` to test the changes. A nice testing
tool is `xbindkeys -mk`, if xbindkeys is installed.
Add the line `xmodmap /home/pacopacorius/.Xmodmap &` to the `~/.xinitrc` 
file to set the keys when the X server is run. 

This is just to be able to bind the G keys to X11 shortcuts. The Macro 
Record key isn't functional yet.

#### Man pages
Just copy everything inside `Documentation/` in `/usr/local/share/man`.
Now you can read the man pages with `man`!


## Plymouth boot and quit splashes
Install Plymouth with pacman. Edit `/etc/default/grub` and add `splash` to
`GRUB_CMDLINE_LINUX_DEFAULT=`. You can also add `quiet` if you don't like the
text waterfall. Run `sudo grub-mkconfig -o /boot/grub/grub.cfg` to generate the 
new grub config and make this change permanent. Plymouth will now always display 
boot and quit splash screens.

The default themes are pretty ugly. Chicago95 already has the Win95 boot and 
quit splash screens ready. Just drop it in `/usr/share/plymouth/themes/` and
run `plymouth-set-default-theme -R Chicago95`. This should do for now, but the
quit screen lasts too little and I also want to make my own themes eventually.

To test Plymouth themes while the copmuter is on, switch to a tty other than
tty1. Plymouth always likes to show its splashes in tty1. Even after you `Esc`
out of the splash screen Plymouth won't allow the screen to be redrawn altough 
keystrokes are normally registered, your computer hasn't hanged. 
I recommend running `plymouthd --debug --no-daemon` on tty1 and then 
`plymouth --show-splash` in tty2, although there's countless more ways to
do it.  Enjoy the pretty show. Be careful not to mess with tty switching
too much because I've managed to bork the input and had to hard reset. To
have plymouth exit gracefully, run `plymouth quit`, this will kill the
plymouth daemon `plymouthd`. You can also see the quit splash by running
`plymouth change-mode --shutdown` before `--show-splash`.  It's `--boot-up`
for the boot screen. Have fun testing!

## Gamepads on Linux

Install evtest for gamepad testing. For applications to be able to use 
the gamepad, it should show up under `/dev/input/js*` or `/dev/input/event*`. 
Since my dark blue Logitech controller is relatively new, all I need to do
is load some extra kernel modules. `joydev` is definitely a must, I'm not
sure if `analog` is.  These are automatically loaded on this pc (I think,
I may have added them manually via `modprobe`), but if they weren't, I should
have added them to the `/etc/mkinitcpio.conf` file.

The wrong buttons seem to be registering on my gamepads, also I should 
configure the dead zones because they are wack.

## Xresources tricks
I unfortunately found out that my urxvt
install does not support pixmaps or any sort of background images, so no
fancy transparency stuff for me. If I ever want to use that stuff I'll have
to either manually compile or install the aur `rxvt-unicode-pixmap` package.

#### Copying and pasting in urxvt
Meta+ctrl+c copies the selection to the clipboard and
primary and Meta+ctrl+v pastes the primary in the terminal. This is quite
the lifesaver, before i selected text, right clicked and selected copy
selection to clipboard option from the popup menu, a process that could
be kindly described as agonizing. 


#### tabbed urxvt
I enabled the tabbed perl extension by adding the line `URxvt.perl-ext-common: tabbed`
in my `.Xresources` file.
which provides another, more convenient way to open multiple terminal
instances without making a mess all over my tiling desktop and without
having to use a power tool like tmux. All the functionality is contained
within Shift+arrow keys. 

To set the tab colors, you need to use color indices 0-15. Color values
do not work on their own. This is a good time to set Xresources colors other than
just the foreground and the background.

#### Automated colors using #define
Adding the line `#define VARIABLE_NAME(all caps) #color value` I now
only have to change the global variables in the .Xresources file and
all Xresources based applications will update automatically. With this
method I can probably set other variables as well.

#### Automated colors in tmux
Using e.g. `color1` or `color15` in tmux.conf will let tmux access
the Xresource colors. This makes it so that whenever I update 
the Xresource colors, tmux gets updated to use those colors too 
automatically. Will probably save me some time in the long run.
