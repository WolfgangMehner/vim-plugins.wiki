You can use the latest development version published here, although we do not recommend this.

If you want to do so anyway, you can follow this procedure to install the C-Support.

1. Clone the repository or downloaded the code into a directory $VIMPLUGINS.

2. Go to your vim directory (containing doc/, ftplugin/, plugin/, ...) and execute: <br>
<code>ln -s $VIMPLUGINS/autoload/mmtemplates autoload/mmtemplates</code> <br>
<code>ln -s $VIMPLUGINS/plugin/c.vim plugin/c.vim</code> <br>
<code>ln -s $VIMPLUGINS/doc/csupport.txt doc/csupport.txt</code> <br>
<code>ln -s $VIMPLUGINS/doc/templatesupport.txt doc/templatesupport.txt</code> <br>
This will give you the latest updates for the plug-in and the corresponding documentation. If you already installed the plug-in as published on vim.org, this will suffice.

3. If you want to perform a complete installation, also add the data: <br>
<code>ln -s $VIMPLUGINS/c-support c-support</code>

4. You can use our suggestion for a filetype plug-in as well: <br>
<code>ln -s $VIMPLUGINS/ftplugin/c.vim ftplugin/c.vim</code>

For the other plug-ins you can follow a similar procedure.
You can find a list of files each of the plug-ins needs in the corresponding readmes (section "Files").