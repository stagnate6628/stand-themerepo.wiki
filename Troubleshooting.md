# "The directory is not empty"

If you get an error relating to a directory is not empty, find the folder in the Stand directory that is the parent of the directory found in the error. Delete everything in the parent directory or the directory itself.

For example the error is: `remove: The directory is not empty.: C:\users\username\AppData\Roaming\Stand\Theme\whatever\goes\here`, you can simply delete everything inside `C:\users\username\AppData\Roaming\Stand\Theme` or the folder itself.

Usually the script should handle this for you but if you have garbage in these directories, then it may fail.

# Header doesn't look like its preview

This only applies for animated headers as static headers should work just fine...

As I currently don't have any means of determining the Frame Interval for a header, you may want to adjust the rate of the animation for your needs.


# Theme doesn't look like its preview

Some themes may come with a lua script to draw additional textures. If the theme you downloaded does supply one, make sure the script is loaded; these scripts will be prefixed with '[ThemeRepo]'. These should already load with the profile so you may need to manually load the profile again.

For example if you selected the `Impulse` theme, make sure the `[ThemeRepo] Impulse` lua is loaded.

If you are using "Apply To Active Profile", I HIGHLY recommend you use a new profile that does not have any appearance settings configured. If you do,  then the theme will not apply correctly. 

# Downloading issues

In most cases, you shouldn't have run into any issue downloading any files.

However, if that is not the case then it may help to use Cloudflare's DNS service https://developers.cloudflare.com/1.1.1.1/.

**OR**

Create a file called "doh.txt" in your Stand folder. If you already have Stand injected, unload then inject. Now you should be using Cloudflare DNS over HTTPs. This simply routes Stand's traffic through the 1.1.1.1 DNS. [Video guide](https://cdn.discordapp.com/attachments/1072467226495569990/1098047924128194580/SkrqFfW.gif)

# Manual downloading
Although you shouldn't have any issues downloading anything, you may attempt to manually install a theme yourself. Download the repository as a zip and find whatever you are looking for. The repository matches Stand's directories practically 1:1 (except for some cases). 

You can reference the **Theme Installation** guide here: https://support-docs.stand.gg/installing-themes/

\*This method doesn't apply well to themes with subheaders/footers. This may require minor code edits.

# If all else fails
If you have a reproduceable issue, then you can make an issue detailing how to reproduce the issue. Make sure you provide any relevant info.