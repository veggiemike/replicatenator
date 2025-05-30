AC_PREREQ([2.65])

m4_define(replicatenator_major_version, 0)
m4_define(replicatenator_minor_version, 1)
m4_define(replicatenator_micro_version, 0)
m4_define(replicatenator_devtag, [dev])
m4_ifnblank(replicatenator_devtag,
	[m4_define(replicatenator_version, replicatenator_major_version.replicatenator_minor_version.replicatenator_micro_version-replicatenator_devtag)],
	[m4_define(replicatenator_version, replicatenator_major_version.replicatenator_minor_version.replicatenator_micro_version)])

AC_INIT([Replicatenator], [replicatenator_version], [veggiemike@sourceruckus.org], [replicatenator])
AC_CONFIG_AUX_DIR([.])
AC_CONFIG_MACRO_DIR([m4])

AC_SUBST(REPLICATENATOR_MAJOR_VERSION, replicatenator_major_version)
AC_SUBST(REPLICATENATOR_MINOR_VERSION, replicatenator_minor_version)
AC_SUBST(REPLICATENATOR_MICRO_VERSION, replicatenator_micro_version)
AC_SUBST(REPLICATENATOR_DEVTAG, replicatenator_devtag)

AM_INIT_AUTOMAKE([dist-xz no-dist-gzip tar-pax foreign subdir-objects color-tests])

AC_PROG_INSTALL
AC_PROG_MKDIR_P
AC_PROG_LN_S


# check for python
#
# NOTE: Things should work as far back as 3.5 (when subprocess was
#       added), but original development was on Ubuntu 18.04 (which
#       had python 3.6) and anything older than that hasn't been
#       tested.
#
# FIXME: audit this
#
min_python=3.5.0
AM_PATH_PYTHON($min_python)

# check for required python modules
#
# NOTE: By setting min_python above, we *should* have all these.  But
#       let's double-check just to be absolutely sure.  Specifically,
#       lzma could have been left out of the system's Python
#       compilation if the lzma libraries were missing.
#
# FIXME: audit this
#
AC_DEFUN([NEEDED_MODS],
  [dnl NOTE: comment out via dnl inside AC_DEFUN
   argparse
   os
   sys
  ])
m4_foreach_w([M], NEEDED_MODS,
  [AS_IF([test "M" != ""],
     AM_CHECK_PYMOD(M, [],
       [],
       [AC_MSG_ERROR([Missing required Python module: "M"])]))
  ])


# check for sed /w --in-place
#
# NOTE: Using sed -i in makefiles is frowned upon because it's not
#       portable.  We make 'sed -i' a requirement and check for it here
#       because... I like it and I think pretty much everyone has it.  But
#       I do want to get bonked upside the head if it's going to cause
#       problems.
#
AC_PROG_SED
AS_TMPDIR(replicatenator-)
AC_CACHE_CHECK([whether $ac_cv_path_SED supports -i], [replicatenator_cv_sed_i],
  [AS_IF([touch $tmp/sed && $ac_cv_path_SED -i 's|||' $tmp/sed 2>/dev/null],
      replicatenator_cv_sed_i=yes,
      replicatenator_cv_sed_i=no)])
rm -f $tmp/sed && rmdir $tmp
if test $replicatenator_cv_sed_i != yes; then
    AC_MSG_ERROR([Replicatenator requires sed -i])
fi

# check for needed programs
#
# FIXME: audit this
#
AC_DEFUN([NEEDED_PROGS],
	 [dnl needed at build-time
	  help2man
	  dnl needed at run-time
	 ])

m4_foreach_w([P], NEEDED_PROGS,
  [AC_PATH_PROG(m4_bpatsubst(m4_toupper(P), [\.], [_]), P)
   AS_IF([test "$m4_bpatsubst(m4_toupper(P), [\.], [_])" = ""],
     AC_MSG_ERROR([Could not find P]))
  ])


# check for pandoc and disable building of markdown version of manpage
# (only needed so we can see it on the gitweb page)
AC_PATH_PROG(PANDOC, pandoc)
AS_IF([test "$PANDOC" != ""], BUILD_MARKDOWN=yes, BUILD_MARKDOWN=no)
AC_SUBST(BUILD_MARKDOWN)
AM_CONDITIONAL([BUILD_MARKDOWN], [test x$BUILD_MARKDOWN = xyes])


AC_CONFIG_FILES([Makefile
		 src/Makefile
		 src/replicatenatorconf.py
		 ])
AC_OUTPUT


# Create a fully expanded variable out of one with embedded path variables.
#
# NOTE: This might not be the best way to fully expand the variable, but it
#       works for me.  It might be portable.  It might not.  Fingers
#       crossed.
#
# NOTE: This only works if we make sure $prefix has been set already...
#       otherwise we end up with NONE in our path.
#
expandit()
{
  test "$prefix" = "NONE" && prefix=/usr/local
  result=$1
  while :; do
    temp=`eval echo $result`
    test "$temp" = "$result" && break
    result=$temp
  done
  echo $result
}


echo
echo
echo
echo "------------------------------------------------------------------------"
echo "$PACKAGE_STRING"
echo "------------------------------------------------------------------------"
echo
echo "Configuration Options Summary:"
echo
echo "Python:"
echo "  Interpreter..........: $PYTHON"
echo "  Version..............: $PYTHON_VERSION"
echo
echo "Installation:"
echo "  prefix...............: $prefix"
echo "  pkgdatadir...........: `expandit $datadir/$PACKAGE_TARNAME`"
echo
