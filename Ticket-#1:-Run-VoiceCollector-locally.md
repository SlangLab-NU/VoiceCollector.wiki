# For running app through VSCode

## Client Side:
- Install the yarn extension at Link: https://marketplace.visualstudio.com/items?itemName=gamunu.vscode-yarn
- Ensure you are in the 'web' directory and run ``` npm install -g yarn ```
- Follow directions in the 'web' README.md

### No known issues

## Server Side
- To use conda commands, install Miniconda at link: https://docs.conda.io/en/latest/miniconda.html
- Within project directory, press _ctrl+shift+p_ start typing the Python: Create Environment command to search, and then select the command. The command presents a list of environment types: Venv or Conda.
- Select version of Python to use 

The following dependencies from the server README can now be installed:

Install PyTorch <https://pytorch.org/get-started/locally/>

```bash
conda create -n voice-collector python=3.9.4
conda activate voice-collector
pip install -r requirements-dev.txt
```
- Ensure that all libraries listed in the _requirements-common.txt_. file are installed.
- Add a .env file with the data from the VoiceCollector.-.DBSchema PDF 
- Install ffmpeg (required by `pydub` to read audio formats other than wav), follow <https://github.com/jiaaro/pydub#getting-ffmpeg-set-up>.
   - *FOR WINDOWS USERS: run ```scoop install ffmpeg``` (Other install options found at: https://www.gyan.dev/ffmpeg/builds/)
- To run the app in debug mode,
```bash
flask run --debug
```

### Issues
- Getting ffmpeg set up. For windows, the link at: https://github.com/jiaaro/pydub#getting-ffmpeg-set-up tells you to "Download and extract libav" from a provided link, but that link no longer exists. This causes issues when running the program and submitting audio files. This is addressed by following (*) step above

- Following the above installation steps, the following libraries were still required to be installed: Run ```pip install```:
- flask
- flask_cors
- jsonschema
- botocore
- pymysql
- python-dotenv
- boto3
- jiwer
- metaphone
- pydub
- huggingsound
- webrtcvad
