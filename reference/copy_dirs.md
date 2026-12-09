# Copy files from a folder

This function copy files using \`fs::dir_copy\` from and input folder to
an output folder and eliminates the \`\_vintage\` folder (made
explicitly to copy \`\_aux\` and \`estimations\` folders)

## Usage

``` r
copy_dirs(dirs, output_path, input_path, ext = NULL)
```

## Arguments

- dirs:

  Name of the directory to be copy

- output_path:

  where to create new folder

- input_path:

  file address to the PIP API data. Default is..

- ext:

  If only one extension is needed. Examples are "fst","qs" or "dta".

## Value

TRUE
