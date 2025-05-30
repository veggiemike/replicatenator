dist_bin_SCRIPTS =
dist_bin_SCRIPTS += replicatenator

pkgdata_DATA =
pkgdata_DATA += replicatenatorconf.py

install-exec-hook:
	sed -i 's|^#!.*|#!$(PYTHON)|' $(DESTDIR)$(bindir)/replicatenator
	sed -i 's|__DEV__||' $(DESTDIR)$(bindir)/replicatenator
	sed -i 's|__PKGDATADIR__|$(pkgdatadir)|' $(DESTDIR)$(bindir)/replicatenator
