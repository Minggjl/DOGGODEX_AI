#IMPORTANT
You probably need to install jupyterlab in order to run the code on your localhost.
https://jupyterlab.readthedocs.io/en/stable/getting_started/installation.html
Please refer to this for installation. Packages needed are stated in the run.ipynb file

# DOGGODEX AI

Repo containing all files related to our FYP project's AI model

## MODELS

The models were developed using a variety of architectures(YOLOv8 and VGG16 for now)
Further testing will be done to find the ideal combination of detector and classification models that will serve their purpose in our project

## DATASETS

The datasets used were the Stanford dog database which contains 120 different dog breeds as well as some kaggle disease dataset which contains 3 different diseases(Hypersensitivity allergic dermatitis, Bacterial dermatitis, Fungal Infection) + Healthy dog images.
However for the purpose of our initial demo on 18/12, the V1 dataset contains only 7 breeds. The disease datasets will be further expanded in time to come, but for now these will suffice for our demo
The 6 breeds are:
1. Chihuahua
2. Japanese_spaniel
3. Maltese
4. Pekinese
5. Shih-Tzu
6. Blenheim_spaniel
7. Papillon

## Technologies Used

- Python
- PyTorch
- NumPy
- Pandas
- Matplotlib
- Scikit Learn


## Installation

1. Clone the repository:

```bash
git clone https://github.com/username/project-name.git
```

2. Navigate to the project directory:

```bash
cd project-name
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage

Run the following command:

```bash
python src/main.py
```

Explain any additional configuration or input files required.

## Results

Include screenshots, output examples, performance metrics, or other relevant results.

## Future Improvements

- Improvement 1
- Improvement 2
- Improvement 3

## Contributors

- Your Name

## License

This project is licensed under the MIT License.
