## Summary 

![image](https://scenedetect.com/en/latest/img/pyscenedetect_logo_small.png)


[PySceneDetect](https://scenedetect.com/en/latest/) is a command-line tool from [Brandon Castellano](https://scenedetect.com/en/latest/) to detect scene changes in a video file and carry out tasks based on that data.



<br><br>

## Example

You might consider using PySceneDetect e.g. if you wanted to: 

- re-cut a video where you only have the final output, not the footage or EDL/XMLs etc.
- export an image for each scene as a storyboarding study


<br>

## Prerequisites

<br>

Larger dependencies: 
- Python (follow the instructions at: https://www.python.org)
- pip (see here: https://pip.pypa.io/en/stable/installation/)

<br>

Install the rest of the dependencies via pip: 
- Numpy (python package): `pip install numpy`
- Click: `pip install Click`
- tqdm: `pip install tqdm`
- appdirs: `pip install appdirs`
- PyAV: `pip install av`
- OpenCV: `pip install opencv-python` 
- ffmpeg: `pip install ffmpeg`
- mkvtoolnix: `pip install pymkv`


<br>

## Installation of PySceneDetect

- PySceneDetect: `pip install --upgrade scenedetect`


<br>

## First test of PySceneDetect

The PySceneDetect website offers a link to a sample James Bond file with which to test PySceneDetect. Get the file from here: https://scenedetect.com/en/latest/examples/usage-example/

<br>

In your terminal, navigate to where you have an mp4 video file: 

- `cd [folder_name]` (you can also type in 'cd' and drag the folder in the terminal window and hit 'Enter')
- type the following line in your terminal: `scenedetect --input goldeneye.mp4 detect-adaptive list-scenes save-images`

<br>

## Expected Behaviour

- using the above command, the folder should be populated with a CSV file and several images from the video. 
- if the result differs from what you desired, tweak the parametres following the instructions on [this page](https://scenedetect.com/en/latest/examples/usage-example/#tweaking-detection-parameters).  


<br>

## Oxygen XML Author DITA version
- [PDF export version](https://github.com/dtolonen/technical_writing_portfolio/blob/main/pyscenedetect.pdf)
- [Zipped Oxygen XML Author project folder](https://github.com/dtolonen/technical_writing_portfolio/blob/main/pyscenedetect.zip)


<br>

## Reference

You can find the Github repository for PySceneDetect on this page: https://github.com/Breakthrough/PySceneDetect
