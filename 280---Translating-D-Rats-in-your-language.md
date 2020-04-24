The labels dictionaries used by D-Rats are translated using the gettext module using the dictionaties located into the "locales".

the dictionaries are compiled in ".mo" but can be reversed to ".po" to be edited (e.g. with tool ("poedit"):

With installed poedit you can use:

START -> RUN (cmd)

/program files/poedit/bin/msgunfmt ab_AB.mo > ab_AB.po