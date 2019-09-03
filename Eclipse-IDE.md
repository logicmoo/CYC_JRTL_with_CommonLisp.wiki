Cusp (a version of Swank Server) adds live at runtime groveled language support/documentation to your IDE

# Install

Install Eclipse IDE 3.7+

Install CUSP into Eclipse  Window->Install New Software-> New Update Site: `https://raw.githubusercontent.com/TeamSPoon/CYC_JRTL_with_CommonLisp/master/cusp/update-site/` _[Human Viewable](https://raw.githubusercontent.com/TeamSPoon/CYC_JRTL_with_CommonLisp/master/cusp/update-site/site.xml)_



# Notes

_[The Client Source code](https://github.com/TeamSPoon/CYC_JRTL_with_CommonLisp/tree/master/cusp)_, in this case, is written in java and the original author's CUSP did not keep up with all the SLIME/SWANK protocol updates (and non-protocol changes).
So we pinned one version of the lisp packages `SWANK-*` and renamed to `CUSP-*` to avoid current and future conflicts and as well moving to port `3005` which allows CYC to run an _up to date_ (via [Quicklisp](https://www.quicklisp.org/beta/)) version of SWANK Server for [[Emacs|EMACS IDE]] and [[Atom|Atom IDE]] IDE support from port `4005`.

We still are continually updating the CUSP _[Server Source code](https://github.com/TeamSPoon/CYC_JRTL_with_CommonLisp/tree/master/platform/site-lisp/cusp)_ to allow non-CL content from users' [[CycL|CycL Language]] rules, [[SubLisp OOP|SUBLOOPS]], Java runtime and Javadocs to appear in popups and autocompletion of each other.   _(iow, comes from and adds to `.lisp`, `.class`, `.jar`, `.subl`, `.cycl`, `.pddl`, and even `.ke`)_    Still, we need to figure out some agreed-upon way with the SWANK developers to for this "extra-info" into _up to date_ SWANK servers.


Hopefully soon, this same infrastructure created will be used to supply [[Language Server Protocol]] (LSP). 


# Running

On one machine (remote or local) Run the CYC Server:

`./abclc --rcyc --cusp` 

or `./abclc --rcyc --all-features`


The Eclipse PDE Client will connect to the server (defaults to `localhost:3005`)

Configured in Window -> Preferences -> CUSP


# Screenshot

![CUSP ](https://www.dropbox.com/s/4abgt3wlto4no6a/Screenshot%202019-04-29%2021.38.51.png?raw=1)



Full list of threads

![Full list of threads](https://www.dropbox.com/s/4ujo75ml55sz7y0/Screenshot%202019-06-12%2017.02.49.png?raw=1)