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

all: cesaro.eps cesaro.pdf cesaro.png

cesaro.eps: cesaro.gle
	gle -device EPS -cairo  cesaro.gle

eps: cesaro.eps

cesaro.pdf: cesaro.gle
	gle -device PDF -cairo  cesaro.gle

pdf: cesaro.pdf

cesaro.png: cesaro.gle
	gle -device PNG -cairo -DPI 150 cesaro.gle

png: cesaro.png

clean:
	-$(RM) cesaro.eps cesaro.pdf cesaro.png
	-$(RMDIR) .gle