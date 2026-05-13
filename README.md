# Electricity Theft Detector

## Must Have

- Docker Must be installed on your machine.
- Install from here: https://www.docker.com/products/docker-desktop
- Open Docker Desktop App

## How to run:

- Clone the repository
- Open terminal and navigate to the project directory
- Run the following command to build the Docker image:
  ```
  docker build -t electricity-theft-app .
  ```
- After the image is built, run the following command to start the container:
  ```
  docker run -p 8501:8501 electricity-theft-app
  ```
- Open your web browser and go to `http://localhost:8501` to access the application.
- You can upload your dataset and use the application to detect electricity theft.

## Note if you want to run with GPU:

- Make sure you have NVIDIA Docker installed and your GPU drivers are up to date.
  - Install NVIDIA Docker by following the instructions at https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html
- Use the following command to run the container with GPU support:
  ```
  docker run --gpus all -p 8501:8501 electricity-theft-app
  ```
- This will allow the application to utilize the GPU for faster processing.
