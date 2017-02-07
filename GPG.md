# GPG: GNU Privacy Guard

For information on GitHub and GPG, see [GitHub Help: About GPG](https://help.github.com/articles/about-gpg/)

We will be using gpg from Cygwin (see other topics later about how to load this.)

* We will also be using git from Cygwin.
* Due to the problems with configuring git that comes with git GUIs, we will be using SourceTree configured to use an external version of git (ie the Cygwin git).

## Generate a GPG key

Type the following in a Cygwin shell (The computer prompts are in bold type.  Some questions only require you to hit the &lt;enter&gt; key.):

**$** gpg --gen-key<br/>
**Your selection?** &lt;enter&gt;<br/>
**What keysize do you want? (2048)** 4096<br/>
**Key is valid for? (0)** &lt;enter&gt;<br/>
**Is this correct? (y/N)** y<br/>
**Real name:** _Sharon Green_<br/>
**Email address:** _your-email@gmail.com_<br/>



