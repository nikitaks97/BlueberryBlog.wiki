Welcome to the BlueberryBlog wiki!

Steps to locally run the application

1. Create a vritual environment and activate it.
(A virtual environment keeps your project’s dependencies isolated from the global Python installation, preventing conflicts and ensuring reproducibility) 

![image](https://github.com/user-attachments/assets/e368c28c-3c16-4b4d-bd6b-1e06716bcfd0)

2. Install pip/upgrade pip

command: pip install --upgrade pip

![image](https://github.com/user-attachments/assets/67e55b34-ad8b-4f46-90e3-4736b773e07f)

3. Install dependencies

![image](https://github.com/user-attachments/assets/5693f4b4-b470-4c78-a415-f90f88a4c232)


4. Run tests

command: pytest (Runs all the tests in the source code)

![image](https://github.com/user-attachments/assets/6270dbdd-1e47-4930-b046-0964181f5d7d)


5. Run and test the app is running locally

command: python -m flask run

![image](https://github.com/user-attachments/assets/9473dbe5-652c-499d-ab3b-f1f60aa88077)

![image](https://github.com/user-attachments/assets/9ffe5bf4-23f6-4800-8d24-dd6b3a27419a)


6. Run as docker container (standalone )

Build the docker image 

command: docker build -t image_name . (. here represents current working directory ie Dockerfile's path.

![image](https://github.com/user-attachments/assets/44d9177c-909f-4ff1-9de3-a588f16a22b8)

Tag and push the docker image to dockerhub for later use.

docker tag blueberryblog nikitaks997797/blueberryblog:v1.0

docker push nikitaks997797/blueberryblog:v1.0

![image](https://github.com/user-attachments/assets/e7bde679-843d-4515-85dd-9aa8b3180d24)

Run application inside a docker container 

command: docker run --rm --name blueberryblog -p 5000:5000 blueberryblog

![image](https://github.com/user-attachments/assets/c2fb050b-74e7-4144-be5c-c28452f7befd)

![image](https://github.com/user-attachments/assets/1106a338-ee1d-42c3-b7b8-3d146172373f)


7. Deployed to kubernetes using github actions 

![image](https://github.com/user-attachments/assets/37cb215f-0c2c-4ef1-8227-61cdfe88df56)



 


