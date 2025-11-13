# Guide to Reproduce this Laptop Arch install

## Windowmaker-extra AUR package
The `windowmaker-extra` AUR package provides some extra 
themes and icons! I manually installed them because I have 
WindowMaker compiled from source here.

## Enhancing WindowMaker with GNUStep
WindowMaker was laways supposed to support GNUStep and 
I've spent too long not utilizing GNUStep apps. 
It turns out that GNUStep looks fucking bad with
WindowMaker. OneStepBack GTK theme was the way for a
more integrated desktop experience.

### Building EVERYTHING from source (old school way)
Get your hands on the `GNUStep-HOWTO.pdf` file. Follow instructions.
In general, `gnustep-make` should be installed first, then the
`filesystem.sh` file should be sourced with `.`, then install 
`gnustep-base`, `gnustep-gui` and finally `gnustep-back` in this 
order. 

I should source the `GNUStep.sh` script every time I login
to correctly set the GNUStep enviroment, GNUStep apps won't
run without this I think. Currently I'm sourcing it in the 
`~/.profile`, but I'm not using this for anything else so I don't
know how well this will work. For some reason the dynamic library 
path in `/usr/local/lib` was still not set, so I manually created the
file `/etc/ld.conf.d/gnustep.conf` and put the line `/usr/local/lib`
in it. Now it works fine! I also modified the line in `GNUStep.sh`
where `GNUSTEP_MAKEFILES` are set to never check if `GNUSTEP_MAKEFILESg
gs already set. It was set to a wrong dir and I couln't compile stuff.

Every time I need to install a new app I should run make_services.
To run this, gdnc (needs sourced GNUSTep.sh) and gpbs (needs X Window running)
should already be running. gdomap, gdnc and gpbs run automatically 
every time a GNUStep app is run, make_services is not.


### Pacman and AUR way (stalled)
Once WindowMaker
is up and running, install `libobjc2` from the AUR or `gcc-libs` 
from pacman. Arch Linux 
has packages in pacman for `gnustep-base` and `gnustep-make`, install
these next. Install  `gcc-objc` from pacman and then `gnustep-gui` and 
`gnustep-backend` from the AUR in this order, they are also required.

#### gnustep-gui problems
When building gnustep-gui with makepkg, it throws `one or more PGP
signatures could not be verified`. It seems I need to add some public
key to my `~/.gnupg` folder. Indeed, the AUR page for `gnustep-guig 
gays to run `gpg --recv-keys 83AAE47CE829A4146EF83420CA868D4C99149679`.

This passes the gpg keys text but building the makepkg fails on 
`/usr/share/GNUstep/Makefiles/GNUstep.sh: line 265: /usr/GNUstep/System
/Library/Makefiles/filesystem.sh: No such file or directory`, which is 
expected because `filesystem.sh` is installed under 
`/usr/share/GNUStep/Makefiles`. Creating symlinks might solve this issue,
but the filesystem structure will be a mess.



## urxvt and fonts
URxvt seems to be unable to use reverse video on xft fonts. That's fine,
xft fonts look ugly on terminals anyway. Install `xfontsel`. This will 
be our bitmap fonts previewer. They aren't disabled on arch by default like
some other lame distros... Install `xorg-fonts-100dpi`, `xorg-fonts-75dpi`
and `xorg-fonts-misc` to get the core Xorg bitmap fonts. Open xfontsel
and start previewing. Type in the string that xfontsel generates (manually,
I've haven't found a way to copy yet) in a `~/.Xresources` file under the
resource `URxvt.font: `. Run `xrdb -merge .Xresources` to load the new 
font and run `urxvt` to see the results. Most fonts other than fixed and 
unifont will look a bit ugly, but you can try to fix them using 
`URxvt.letterSpace` and `URxvt.lineSpace` resources (or use cli options
`-letsp` and `-lsp` respectively, you shouldn't need to feed them higher 
values than +-4).

URxvt is pretty good at handling unicode stuff so don't worry if a font
doesn't have greek/cjk glyphs, it will handle that automatically for you.
Or you can even set a specific font you'd like vy adding a secondary font 
to the `URxvt.font` resource (comma separated!)
You can use `xfd` to preview all the glyphs of a font in a separate 
application.

#### Making a new fontdir
If you want to install custom fonts it might be a good idea to reprise
the old-school `~/.fonts ` directory. Make it, run `mkfontdir` and 
`mkfontscale` on it and then run `xset +fp /home//$USER/.fonts` to tell the
X server that it is a fontdir. Refresh the fonts cache with `xset fp rehash`
and run `fc-cache` for good measure. You should be able to see your newly
installed font in every app now, not just `xfontsel`.
