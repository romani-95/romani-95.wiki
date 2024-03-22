module purge
module load Cray/22.09
ml PrgEnv-gnu cray-fftw cray-hdf5 cray-netcdf

wget[ https://www.abinit.org/sites/default/files/packages/abinit-9.8.4.tar.gz](https://www.abinit.org/sites/default/files/packages/abinit-9.8.4.tar.gz)
tar xzf abinit-9.8.4.tar.gz

cd abinit-9.8.4_modif/

mkdir build 
cd build

cp ../abinit-9.8.4/build/config.ac9 . 

../configure --with-config-file='build.ac9'
make -j 16


#########################################################################################################################
config.ac9:

