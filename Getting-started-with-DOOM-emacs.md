# Emacs and configuration frameworks

Emacs per se, once installed, has virtually no pre-configuration. For
this reason it is called "vanilla" (i.e. plain) emacs. To add some
configuration that can get you started more quickly, you can install a
"configuration framework", which is installed on top of vanilla emacs to
set several config options to certain values.

There are several config frameworks. I tried Spacemacs first but
switched to Doom because I felt it was more straightforward to me (it
might be the other way round for you!). In the following I will assume
you will start with Doom.

# Install emacs and Doom

This [Getting
started](https://github.com/hlissner/doom-emacs/blob/develop/docs/getting_started.org)
page (from the Doom documentation) explains how to install prerequisite
software and the latest version of emacs and how to install doom.

As it says in the Getting Started page, I recommend installing emacs
with homebrew, as it will make things easier for you in the future. If
you haven't already, this is the right time to familiarise yourself with
git ([official page](https://git-scm.com/); [Pro
git](https://github.com/hlissner/doom-emacs/blob/develop/docs/getting_started.org)
book, very nice if you are just starting with git; [Tower git
tutorial](https://www.git-tower.com/learn/git/ebook/) which is more
condensed and works very well as a primer) and
[homebrew](https://brew.sh/).

# Learn vim navigation

Doom uses by default the navigation shortcuts (called "keybindings")
from vim, so if you don't know about them, I recommend learning about
them first. You can do it by running vimtutor in the macOS terminal, or
online [here](https://www.openvim.com/).

Tip: running vimtutor will open the tutorial file in vim. To exit from
vim you should press ESC, then : (colon) followed by q then ENTER (the
meaning of all this is explained in the tutorial).

# Watch Zeiste Programming's videos

I found these videos **very** helpful and easy to follow:
[<u>https://www.youtube.com/playlist?list=PLhXZp00uXBk4np17N39WvB80zgxlZfVwj</u>](https://www.youtube.com/playlist?list=PLhXZp00uXBk4np17N39WvB80zgxlZfVwj)

I recommend watching at least the first 8 (but you should totally watch
them all! I haven't finished yet myself).

It's helpful to play with emacs while following along the videos, so
that you can learn by doing.

# Emacs modes

A "mode" in emacs is a state that enables specific commands that are
relevant for the context in which the mode has been activated. For
example, if you open a markdown file, the markdown mode will be
activated. If you open a directory with dired, the dired-mode is
activated, and so on.

# Doom configuration

As explained in the videos and
[here](https://github.com/hlissner/doom-emacs/blob/develop/docs/getting_started.org#configure),
you can configure doom with the following files: init.el, config.el,
packages.el.

In brief, init.el allows you to turn on doom "modules" (i.e. bundles of
packages), config.el is where you can set configuration variables (like
theme, typefaces, package settings, etc), packages.el is where you
declare extra packages to be installed.

They are well documented, do reading through them should give you an
idea on how to get some basic customisation done.

# Project management with projectile

Zeiste's videos go through the package projectile, but after watching
them it was very helpful to read the very well written projectile
[documentation](https://docs.projectile.mx/projectile/index.html).

Just FYI: I had some issues with the automatic project discovery
function, so I deactivated that and set directories to search projects
in.

# BibTeX mode

If you are starting a PhD, you will sure wanna learn LaTeX and BibTeX
(very likely you already know about them). For BibTeX, a reference
manager, I really recommend learning about
[bibtex-mode](http://www.jonathanleroux.org/bibtex-mode.html) and
[ivy-bibtex](https://github.com/tmalsburg/helm-bibtex#key-features).

# R in emacs

Emacs can deal with R too, by activating the ess module in the config
file init.el. ess stands for Emacs Speaks Statistics. I have just
started using it so can't really say much yet.

# org-mode

org-mode is definitely what you want to look into for note taking,
agendas, to dos, anything. Zeiste's videos (from 9 on) go through the
basics, so that's a good place to start from.
