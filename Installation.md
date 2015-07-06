For installation of the EasyMiner project, you have to follow these steps:

1. Install at least one of the available data mining backends
 * [EasyMiner-Apriori-R](https://github.com/KIZI/EasyMiner-Apriori-R) - requires *R server*
 * [EasyMiner-LM-Connect](https://github.com/KIZI/EasyMiner-LM-Connect) - requires [LISp-Miner](http://lispminer.vse.cz), available only for Windows
2. Install and configure **EasyMinerCenter** (available in this repository) with all submodules

##Instalation requirements

##Instalation setup
1. **Download EasyMinerCenter**
 * It is recommended to [download the latest release](https://github.com/KIZI/EasyMiner-EasyMinerCenter/releases).
 * If you would like to try the latest functionality, you can download and install [the latest release from the thread *master*](https://github.com/KIZI/EasyMiner-EasyMinerCenter). Do not forget to pull down also all submodules (located in the directory **/submodules**)
2. **Copy the source codes on the web server and configure user privileges**
 * TODO
3. **Create and configure MySQL databases**
 * The project requires a MySQL database for the application EasyMinerCenter itself. The SQL dump is available in the directory **/install**
 * **TODO** konfigurace databází pro uživatelská data
4. **Generate API KEYS for Facebook and Google authentication**
 * **TODO**
5. **Configure EasyMinerCenter**
 * Configure the application EasyMinerCenter - all configuration parameters, which you have to edit, are saved in the file **/app/config/config.local.neon**. The detail configuration is described on the page [[Configuration]]