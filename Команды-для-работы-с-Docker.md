Для создания образа:  
`sudo docker build --tag test_stand .`  
Для создания образа в мультипотоке (CPU_NUMS = количество потоков):  
`sudo docker build --cpu-shares 4 --tag test_stand .`  
Для запуска:  
`sudo docker run -p 5001:5001 test_stand`
