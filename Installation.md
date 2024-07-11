How to install Bio++.

== Lastest release : Bio++ 3.0.0 ==

=== Ubuntu/Debian packages ===

Bio++ 3.0 packages (<tt>libbpp-core</tt>, <tt>libbpp-seq</tt>, etc.) are available in the Debian Testing repositories (and are subsequently transferred to Debian Stable and Ubuntu). They can be installed using your usual package/program manager.

  
`=== RPM packages ===`

`RPM packages (version >= 2.0.3) are available at [http://download.opensuse.org/repositories/home:/jdutheil:/ http://download.opensuse.org/repositories/home:/jdutheil:].`

=== MacOS X ===

The Bio++ libraries and program are available from Homebrew. You need to add the corresponding tap with the command
<code>
brew tap jydu/homebrew-biopp
</code>
Each library is available as <tt>libbpp-core</tt>, <tt>libbpp-seq</tt>, etc. together with the <tt>bppsuite</tt> programs.

=== Compiling from source ===

Compiling from source is necessary when superuser rights are not available or to install Bio++ to a non-standard location (useful when several Bio++ versions coexist on a system).
Download the source archives individually from GitHub. The compilation and installation procedure is then the same as for compiling the development version.

<tt>libbpp-phyl</tt> depends on [https://eigen.tuxfamily.org Eigen3] (version >= 3.8). Ensure it is installed at standard location.

== Development version ==

[http://en.wikipedia.org/wiki/Git_(software) git] and [http://wikipedia.org/wiki/CMake CMake] are needed to retrieve and compile the source files. They can be installed through the <tt>git</tt> and <tt>cmake</tt> packages in Ubuntu/Debian repositories, and should be present on most servers. You can check whether they are installed on your system simply by typing :
<source lang="bash">
git
cmake
</source>


Installing Bio++ in a custom location greatly helps in compiling and running different programs depending on different Bio++ versions. This section therefore demonstrates how to download the sources in <tt>$HOME/devel/bpp</tt> and install the libraries in <tt>$HOME/.local/lib</tt> and <tt>$HOME/.local/bin</tt>.

We start by creating the directory :
<pre>
PROJECTDIR=$HOME/devel/bpp/
mkdir -p $PROJECTDIR/
</pre>

=== Getting the source files ===

This is done with <tt>git</tt>. Git repository is available from [https://github.com/BioPP GitHub].

You need to download only the components of the library that you want to use. The <tt>bpp-core</tt> and <tt>bpp-seq</tt> components are required by all others, which are otherwise independent. (Example is given for <tt>bpp-popgen</tt> and <tt>bpp-phyl</tt>.)

<pre>
cd $PROJECTDIR
git clone https://github.com/BioPP/bpp-core
git clone https://github.com/BioPP/bpp-seq
git clone https://github.com/BioPP/bpp-popgen
git clone https://github.com/BioPP/bpp-phyl
git clone https://github.com/BioPP/bppsuite
</pre>

At this point the <tt>bpp</tt> directory should contain five subdirectories.

=== Compiling and installing ===

All desired components must be compiled and installed successively, starting with <tt>bpp-core</tt> and <tt>bpp-seq</tt>. Repeat the following steps (example given for <tt>bpp-core</tt>) :
<pre>
cd bpp-core
mkdir build
cd build
cmake -B. -S.. -DCMAKE_INSTALL_PREFIX=$HOME/.local # prepare compilation
make # compile
make install # move files to the installation directory
</pre>

That's it ! The libraries are now installed. For more information on how to compile and run Bio++ dependent programs, see the [[:Category:Usage|Usage]] pages.

<!--  Explanation : CMake can be given internal variables using the <tt>-D</tt> option. The install directory is specified by the CMake <tt>CMAKE_INSTALL_PREFIX</tt> variable. Because our install directories are non-standard (eg. not <tt>/usr/local/lib</tt>), the CMake <tt>CMAKE_LIBRARY_PATH</tt> and <tt>CMAKE_INCLUDE_PATH</tt> variables must also be provided (this is actually dispensable for <tt>bpp-core</tt> given that it does not depend on the other components). -->

=== Notes ===
* <i> Environment.</i> If you install lour libraries in a non standard directory, you should tell where the dynamic libraries are. For example, with bash shell, you can add in your <tt>.bashrc</tt>:
<pre>
export CPATH=$CPATH:path_to_the_library/include    # for compilation
export LIBRARY_PATH=$LIBRARY_PATH:path_to_the_library/lib    # for compilation
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:path_to_the_library  # for execution
</pre>

* <i>Debugging symbols.</i> Usage of a debugger is possible if the option <tt>-D CMAKE_BUILD_TYPE=Debug</tt> is added to the cmake command line.

* On some systems, 64-bits libraries have to be installed in <tt>lib64/</tt> directories instead of just <tt>lib/</tt>. This can be achieved by passing the <tt>-DLIB_SUFFIX=64</tt> option to cmake.

=== Staying up-to-date ===

To update the libraries the basic procedure is :
<pre>
cd bpp-core
git pull # retrieve changes
cd build
cmake ./ # update files list
make
make install
</pre>


Alternatively, the following script can be used :
<pre>
#!/bin/bash

cd $PROJECTDIR
for d in bpp-core bpp-seq bpp-phyl bpp-popgen bpp-raa bpp-qt; do
  if [[ ! -e $d ]]; then
    echo -e "Skip $d (does not exist).\n"
    continue
  fi
  
  echo "Updating $d..."
  cd $d/
  git pull
  cmake .
  if make; then
    echo "Installing..."
    make install >/dev/null
  else
    echo "Compilation error in '$d/'. Abort"
    cd ..
    break
  fi
  cd ..
done
</pre>