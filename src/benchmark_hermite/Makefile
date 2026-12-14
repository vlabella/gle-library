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

all: benchmark_hermite.eps benchmark_hermite.pdf benchmark_hermite.png

benchmark_hermite.eps: benchmark_hermite.gle
	gle -device EPS -cairo  benchmark_hermite.gle

eps: benchmark_hermite.eps

benchmark_hermite.pdf: benchmark_hermite.gle
	gle -device PDF -cairo  benchmark_hermite.gle

pdf: benchmark_hermite.pdf

benchmark_hermite.png: benchmark_hermite.gle
	gle -device PNG -cairo -DPI 150 benchmark_hermite.gle

png: benchmark_hermite.png

clean:
	-$(RM) benchmark_hermite.eps benchmark_hermite.pdf benchmark_hermite.png
	-$(RMDIR) .gle