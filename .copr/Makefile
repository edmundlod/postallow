.PHONY: srpm
srpm:
	$(eval VERSION := $(shell cat VERSION))
	mkdir -p $(outdir)
		tar --transform 's,^\.,postallow-$(VERSION),' --exclude='.git' -czf $(outdir)/postallow-$(VERSION).tar.gz .
	sed -e '/^%{!?pkg_version/d' \
	    -e 's/^Version:.*/Version:        $(VERSION)/' \
	    contrib/rpm/postallow.spec > $(outdir)/postallow.spec
	rpmbuild -bs $(outdir)/postallow.spec \
		--define "_sourcedir $(outdir)" \
		--define "_srcrpmdir $(outdir)"
