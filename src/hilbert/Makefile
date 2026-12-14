#
# gle-library makefile runs on MS nmake.exe or GNU make
#
# -- automatically generated - do not modify all changes maybe lost
#
# NMAKE code here \
!ifndef 0 # \
MV=move # \
RM=del /Q # \
RMDIR=rmdir /S /Q # \
CP=copy # \
MAKE=nmake /nologo # \
SEP=\ # \
CSEP=& # \
INSTALL_INCLUDES=copy ..\include\*.gle "C:\Program Files\gle-graphics\gleinc" # \
!else
# Make code here
MV=mv -f
RM=rm -f
RMDIR=rm -r
CP=cp -f
MAKE=make
SEP=/
CSEP=;
INSTALL_INCLUDES=sudo cp ../include/*.gle /usr/share/gle-graphics/gleinc
# \
!endif

all: hilbert.eps hilbert.pdf hilbert.png

hilbert.eps: hilbert.gle
	gle -device EPS -cairo  hilbert.gle

eps: hilbert.eps

hilbert.pdf: hilbert.gle
	gle -device PDF -cairo  hilbert.gle

pdf: hilbert.pdf

hilbert.png: hilbert.gle
	gle -device PNG -cairo -DPI 150 hilbert.gle

png: hilbert.png

clean:
	-$(RM) hilbert.eps hilbert.pdf hilbert.png
	-$(RMDIR) .gle