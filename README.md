# MexAV-RGBD-Syllables_Dataset_Complementary_Information
Mexican Spanish Audio-Visual Syllables Dataset

The dataset is listed below:
Repository name: “MexAV-RGBD-Syllables, Mexican Spanish Audio-Visual Syllables Dataset”
Data identification number: 10.17632/m8j5xcryff.2
Direct URL to data: https://data.mendeley.com/datasets/m8j5xcryff/2

The study focused on 21 syllables of Mexican Spanish which have a clear pronunciation and associated visemes, according to the Adryna method for speech therapy. The Dynamic syllables included in the dataset  are [A], [BE], [CHE], [DA], [E], [FA], [GA], [I], [JA], [KA], [LA], [MA], [NO], [ÑA], [O], [PA], [RA], [SI], [TE], [U], and [YA]. These syllables include the five vowels [A], [E], [I], [O], [U], and 16 consonants followed by a vowel. 

Data was collected from 10 participants who were recorded while performing 21 Mexican Spanish syllables three times each. Each recording lasted for three seconds.  The participants consisted of three women and seven men aged 21 to 23. The syllables were captured using a Microsoft Kinect v2 sensor, which simultaneously captured RGB images, depth images, and audio data. The RGB frames were captured at a resolution of 1920 × 1080 pixels, while the depth frames were captured at a resolution of 512 × 424 pixels, both at a rate of 30 frames per second (fps). There are 180*3*10 =5,400 images per syllable, giving a total of 113,400 different images.  The audio recordings were captured in WAV format with a sampling rate of 44 Khz and 16 bits per sample. The total of audio recordings are  21*10*3 = 630 WAV files. 

The Kinect v2 sensor was connected to a Dell G5 15 laptop. The data acquisition and extraction software was developed and run in MATLAB R2026a. The computer used for data acquisition had 16 GB of RAM, an 8th-generation Intel Core i7 processor with six physical cores and a base frequency of 2.21 GHz (12 logical processors), a 100 GB SSD, and a 1 TB HDD. The system ran Windows 10 Home and was equipped with an NVIDIA GeForce GTX 1050 Ti GPU with 4 GB of dedicated memory and an integrated Intel UHD Graphics 630 with 8 GB of shared memory.

To acquire data streams from Kinect V2 in MATLAB the following toolboxes, Support Packages and Drivers were used:  Image Acquisition Toolbox, The Image Acquisition Toolbox Support Package for Windows Sensor, and the Kinect for Windows Runtime 2.0. To correspond the depth and rgb images, “pcfromkinect” is used which is part of the Computer Vision Toolbox.

The data was organized into directories named Unit_XX, where “XX” is replaced by the respective syllable. In each of these Unit_XX directories, there are subdirectories corresponding to the 10 participants (P1, P2, …, P10). Within each participant’s folder are subdirectories corresponding to the three repetitions that were recorded (labeled as TRIAL1, TRIAL2, and TRIAL3). And within each of these “TRIAL*” subfolders, the following data is available:

A WAV file XX_Pi_TRIALj_audio.wav, corresponding to audio of syllable XX, performed by person Pi, during TRIALj: This is the audio file recorded for each audio-visual unit. It corresponds to three second of recording.

mouth_crops: This is a folder containing 180 images in PNG format of the mouth region: 90 RGB color images and 90 depth images. The images correspond to 3 s of video recording at 30 frames per second using both the RGB and depth cameras of the Kinect v2 simultaneously.

These images are of 256 x 256 pixels and were obtained by cropping the original RGB images (1920 x 1080 pixels) and the depth images (512 x 424 pixels) centred on the mouth area. This size of image was used since the mouth region is only a small part of the whole scene, and deep learning models such as Resnet use images of size 224x224 pixels.

The image size side used here is a power of two, 256 = 2**8, which is convenient for many algorithms for image analysis. The naming of the files follows the notation XX_Pi_TRIALj_rgb_YY.png, XX_Pi_TRIALj_depth_YY.png for the images of Unit_XX, person Pi, TRIALj, “rgb” ending for the RGB images, and “depth” ending for the depth images.

For example, for images of Unit A, Person1, TRIAL2, images number 35 are named A_P1_TRIAL2_rgb_35.png, and A_P1_TRIAL2_depth_35.png for the RGB and depth images respectively.  Since depth images have 16 bits per pixels, they should be visualized with an image viewer that can handle more than 8 bits per pixel for grayscale images. For Instance, ImageJ software which is used in medical and scientific applications will show correctly the images. Otherwise, in image visualizers such as Microsoft’s Windows Photos application, the image will appear completely black. 


Complementary files in this repository:

The file SHA256SUMS list all the 114,030 files with their asociated 256 bits (64 hexadecimal digits), results of hashing the content of each file using SHA256, this is to check the integrity of each file after download. In most cases, the simple view of the images, or playing the audio will be enough to check that the files are in good condition.  

Participant Metadata file (ID, Sex, Age, Glasses, Facial Hair)
A table inside a pdf file provides the information. 

A suggested speaker-independent train, validation and test split, for machine learning.

