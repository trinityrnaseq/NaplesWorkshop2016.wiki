
# symbolic links

    ln -s source target_name

# pipes

    cat filename | wc -l

# making directories

    mkdir -p  /path/to/new/directory/anywhere

# environmental variables

    export VARNAME=value
    env | grep VARNAME

# removing files and directories recursively

    rm -rf  dirname

> be **very careful** in doing this.  It's unforgiving.

# autocomplete

    type part of a filename, hit tab, and should auto-expand


# column -t 

    cat tab_delimited.txt | column -t 

# using '\' escape for formatting commands

    ls \
    -ltr

# using backticks

    echo `pwd`/filename

# using an editor
    emacs filename -nw

    vim 

# using 'tee' to see and write 

    echo hello world | tee hello.txt

# using 'cat -te' to view ws chars

   cat -te filename

# using other helpful linux utilities

    grep
    find

 # home tilda

     ~

# various ways of listing files

    ls
    ls -1   # single column listing
    ls -l   # long listing
    ls -ltr  # by time, newest at bottom

# viewing text files

     more
     less

# killing programs running in the foreground

      cntrl-C


