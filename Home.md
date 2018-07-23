環境：
１、OS：　windows 10																															
２、Nvidia GPU version:																															
•NVIDIA graphics card with at least 1.6 GB available (the nvidia-smi command checks the available GPU memory in Ubuntu).																														
•At least 2.5 GB of free RAM memory for BODY_25 model 																														
or 																															
2 GB for COCO model (assuming cuDNN installed).																															
•Highly recommended: cuDNN.

# * 1   Clone OpenPose					

git clone https://github.com/CMU-Perceptual-Computing-Lab/openpose

# * 2   Download and install CMake GUI	

cmake --version

# * 3   Microsoft Visual Studio (VS) 2015 Enterprise Update 3

■　参照：　http://blogs.bukutamudigital.com/2016/06/28/visual-studio-2015-update-3-offline-installer/																													
or   https://www.ipentec.com/document/visual-studio-2015-update-3-install																													

Microsoft just release the 3rd update of Visual Studio 2015																											
The download link for iso file : https://go.microsoft.com/fwlink/?LinkId=708984 (around 6.1 GB)																											


# * 4  CUDA 8			

# * 5  cuDNN 5.1:

https://developer.nvidia.com/rdp/cudnn-archive

Windows: In order to manually install it, just unzip it and copy (merge) the contents on the CUDA folder, 																													
usually C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v8.0 in Windows.																													

# * 6  download models					
				
CMake automatically downloads all the Windows DLLs. Alternatively, you might prefer to download them manually:																							



# * 7  Windows - Caffe, OpenCV, and Caffe prerequisites														

Note: Leave the zip files in 3rdparty/windows/ so that CMake does not try to download them again.
																							

# * 8  OpenPose Configuration

a)	Open CMake GUI and select the OpenPose directory as project source directory, and a non-existing or empty sub-directory (e.g., build) where Visual Studio solution (Windows) will be generated. 																													
	 If build does not exist, it will ask you whether to create it. Press Yes.																													


b)   Press the Configure button, set it to Visual Studio 14 2015 Win64 (Windows), and press Finish.																											



c)   If this step is successful, the Configuring done text will appear in the bottom box in the last line.																											


d)   If this step is successful, the Configuring done text will appear in the bottom box in the last line.	Press the Generate button and proceed to OpenPose Building. You can now close CMake.																									


# * 9  OpenPose Building	

**VERY IMPORTANT NOTE: In order to use OpenPose outside Visual Studio, and assuming you have not unchecked the BUILD_BIN_FOLDER flag in CMake, 																														**
**copy all DLLs from {build_directory}/bin into the folder where the generated openpose.dll and *.exe demos are, 																														**
**e.g., {build_directory}x64/Release for the 64-bit release version.																														**
																														
**copy all the dll of																														**
**D:\openpose\build_windows\bin																														**
**To																														**
**D:\openpose\build_windows\x64\Release																														**

# * 10  Run OpenPose								

a) Running on Images																													
																													
build_windows\x64\Release\OpenPoseDemo.exe --image_dir examples\media\																													
																													
build_windows\x64\Release\OpenPoseDemo.exe --image_dir examples\media\  --face --hand																													
																													
																													
b) Running on Video																													
																													
cd D:\openpose>																													
build_windows\x64\Release\OpenPoseDemo.exe --video examples\media\video.avi																													
																													
build_windows\x64\Release\OpenPoseDemo.exe --video examples\media\video.avi  --face --hand																													


output json																													
D:\openpose>build_windows\x64\Release\OpenPoseDemo.exe --video examples\media\video.avi																													
																													
																													
																													
																																																										
																													
c) Running on Camera																													
							


