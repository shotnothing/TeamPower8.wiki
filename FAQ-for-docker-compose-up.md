Before starting, 

1. have you ran this in your terminal? 
```sh
cd ./analytics/
mkdir export
cd ./export/
git clone https://github.com/shotnothing/DSA3101-Checkpoint.git
mv ./DSA3101-Checkpoint/* ./ 
rm -rf ./DSA3101-Checkpoint
# In windows, rm -r -Force ./DSA3101-Checkpoint
cd ../../
```
2. have you set your credentials (create .env.local and set up global environment variables)?

Please read the instructions on [readme: quickstart](https://github.com/shotnothing/TeamPower8)

## Issue 1: Permissions denied

<img width="481" alt="Screenshot 2024-04-25 at 11 31 02 PM" src="https://github.com/shotnothing/TeamPower8/assets/78641248/370bd8b7-e8ab-4c19-b92e-d480783c8658">

Solution:
```sh
sudo chown -R [user] ~/.docker
```
