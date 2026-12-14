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

all: benchmark_mandelbrot.eps benchmark_mandelbrot.pdf benchmark_mandelbrot.png

benchmark_mandelbrot.eps: benchmark_mandelbrot.gle
	gle -device EPS -cairo  benchmark_mandelbrot.gle

eps: benchmark_mandelbrot.eps

benchmark_mandelbrot.pdf: benchmark_mandelbrot.gle
	gle -device PDF -cairo  benchmark_mandelbrot.gle

pdf: benchmark_mandelbrot.pdf

benchmark_mandelbrot.png: benchmark_mandelbrot.gle
	gle -device PNG -cairo -DPI 150 benchmark_mandelbrot.gle

png: benchmark_mandelbrot.png

clean:
	-$(RM) benchmark_mandelbrot.eps benchmark_mandelbrot.pdf benchmark_mandelbrot.png
	-$(RMDIR) .gle