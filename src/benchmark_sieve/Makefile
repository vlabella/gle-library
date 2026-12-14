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

all: benchmark_sieve.eps benchmark_sieve.pdf benchmark_sieve.png

benchmark_sieve.eps: benchmark_sieve.gle
	gle -device EPS -cairo  benchmark_sieve.gle

eps: benchmark_sieve.eps

benchmark_sieve.pdf: benchmark_sieve.gle
	gle -device PDF -cairo  benchmark_sieve.gle

pdf: benchmark_sieve.pdf

benchmark_sieve.png: benchmark_sieve.gle
	gle -device PNG -cairo -DPI 150 benchmark_sieve.gle

png: benchmark_sieve.png

clean:
	-$(RM) benchmark_sieve.eps benchmark_sieve.pdf benchmark_sieve.png
	-$(RMDIR) .gle