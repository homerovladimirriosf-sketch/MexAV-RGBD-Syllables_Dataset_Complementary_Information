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

Complementary files in this repository:

The file SHA256SUMS list all the 114,030 files with their asociated 256 bits (64 hexadecimal digits), results of hashing the content of each file using SHA256, this is to check the integrity of each file after download. In most cases, the simple view of the images, or playing the audio will be enough to check that the files are in good condition.  

