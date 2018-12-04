Welcome to the Thumbico CLI wiki!

The wiki is still in its infancy. Feel free to clone and contribute to this wiki, and open issues or pull requests on the main repository!

## Examples

    thumbicocli movie.mp4

Gets a thumbnail or icon for the `movie.mp4` file, with the default size of 256 x 256 pixels, and saves it in the current directory, as `movie.mp4_thumbicon.png`.

    thumbicocli mockup.png screenshot.png -w=512 -h=512

Gets thumbnails or icons for the specified files, with a requested size of 512 x 512 pixels, and saves them to the current directory, as `mockup.png_thumbicon.png` and `screenshot.png_thumbicon.png`.

    thumbicocli C:\Temp\holiday.jpg -f=jpg

Gets a thumbnail or icon for the specified file, with the default size of 256 x 256 pixels, and saves it in the same directory, as the source file as `C:\Temp\holiday.jpg_thumbicon.jpg`, in JPEG format.

    where /R d:\Downloads *.exe | thumbicocli -d=thumbs

Uses the WHERE builtin Windows command to locate all executable files in the specified directory and all its sub-directories, and sends them as input to Thumbico CLI, that will make and save their thumbicons in the `thumbs` subdirectory of the current directory.

    where /R c:\Users\Public\Pictures * | thumbicocli -w=1024 -d=c:\thumbnails -n={n}-{w}x{h} -f=tiff -ThumbnailOnly

Uses the WHERE builtin Windows command to locate all files in the specified directory and all its sub-directories, and sends them as input to Thumbico CLI, that will generate their thumbnails in the `c:\thumbnails` directory, with a requested width of 1024 and a default requested height of 256, in TIFF format. Sample thumbnail name: `nature-550x1024.tiff`

