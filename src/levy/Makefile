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

all: levy.eps levy.pdf levy.png

levy.eps: levy.gle
	gle -device EPS -cairo  levy.gle

eps: levy.eps

levy.pdf: levy.gle
	gle -device PDF -cairo  levy.gle

pdf: levy.pdf

levy.png: levy.gle
	gle -device PNG -cairo -DPI 150 levy.gle

png: levy.png

clean:
	-$(RM) levy.eps levy.pdf levy.png
	-$(RMDIR) .gle