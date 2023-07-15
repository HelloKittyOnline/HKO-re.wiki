The Server setup is quite complicated and individual steps might change.
Join the discord server and ask in #general-dev for setup help if you run into issues.

1) Download and install [dotnet 7](https://dotnet.microsoft.com/en-us/download)
2) Download and install the [Hello Kitty Online client](https://archive.org/details/pod-19902-setup)
3) Download the [Data files](https://drive.google.com/drive/folders/1rC2jR8SoLvjNesEmTQbImeBj-di1Qura?usp=sharing) and extract everything in the core folder in your HKO install directory.

This makes sure that your client is fully up to date.

4) Download and install MySQL or [MariaDB 10](https://mariadb.org/download/).
5) Download and install [Clean Flash Player](https://gitlab.com/cleanflash/installer/-/releases)
6) Clone this repo to any directory and open a terminal prompt in said directory
7) Open a Mariadb console and input the following:
```
CREATE DATABASE hko;
USE hko;
CREATE TABLE account (
  id bigint NOT NULL PRIMARY KEY,
  username tinytext NOT NULL UNIQUE KEY COLLATE utf8mb4_general_ci,
  password tinyblob NOT NULL,
  data text DEFAULT NULL
);
```
This creates the account database

8) Replace these lines in the Program.cs with your MySQL credentials: https://github.com/HelloKittyOnline/HKO-re/blob/main/Server/Program.cs#L324
9) Replace these lines in the Extractor Program.cs with your paths: https://github.com/HelloKittyOnline/HKO-re/blob/main/Extractor/Program.cs#L86
10) Run `dotnet build`

This will compile the server and Extractor tool.

11) Run the Extractor.exe in the Extractor bin directory to patch your Hello Kitty Online client

12) In the MariaDB console, input the following:
```
INSERT INTO `account` (`id`, `username`, `password`, `data`) VALUES (1, 'test', 0x73b5a6bead178fe1b7442d5944ce297398677173e9a6b3eaa591982510fff09c91797af05be14b8364ee39e5959cb161, null);
```
This will create a user called `test` with the password `asdasdasd`

13) Extract tables.tar from the [Data files](https://drive.google.com/drive/folders/1rC2jR8SoLvjNesEmTQbImeBj-di1Qura?usp=sharing) link into the same directory as Server.exe
14) Copy all [Data JSONs](https://github.com/HelloKittyOnline/hko_data/tree/main/data) to the same directory as the Server.exe file
15) Run `dotnet Server.dll` to launch the Server. It should say `Listening at :25000`
16) Launch HKO and login with the test credentials you created above
17) You should be in the game now!