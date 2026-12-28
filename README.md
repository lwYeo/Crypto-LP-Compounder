# Crypto LP Compounder
Autocompound your LP without fear of rugpull from addtional 3rd party autocompound farms.  
Take control with your LP and reward tokens being directly processed in the project's farm, using your PC/laptop via console/command line.  
> Do note that this is a BETA software, and there is a 1% performance fee to developer on every harvest process.  
> And do not forget that gas fee is required for the process to work.  
> It is recommended that you have a seperate wallet for use with this software.  
> I am not responsible for your usage and investments, as I am not a financial advisor.  
> Please do your own research before using this software.  

Built with .NET 6 SDK, compiled to work with Windows/Linux/MacOS.

### Releases can be found [here](https://github.com/lwYeo/Crypto-LP-Compounder/releases).

## LICENSE

'Crypto LP Compounder' is licensed under the [Apache License, Version 2.0 (the "License")](http://www.apache.org/licenses/LICENSE-2.0);

Libraries are included in the Software under the following license terms:
    
    Nethereum [https://github.com/Nethereum/Nethereum/blob/master/LICENSE.md]
    
    Json.NET [https://github.com/JamesNK/Newtonsoft.Json/blob/master/LICENSE.md]

### Usage

1. Grab a release build for your OS (the app is a console program, compiled for Windows/Linux/MacOS) and run it from a console/command line.
2. Place `settings.json` next to the executable. It lists `SettingsFileNames` — one settings file per compounder instance; ready-to-edit examples live in `Crypto LP Compounder/Settings/` (`settings_WBNB-MOMA.json`, `settings_WFTM-TOMB.json`, `settings_WFTM-YEL.json`).
3. Each per-instance settings file describes the farm/pair to compound. On startup the app checks every setting and interactively prompts for values that are missing or invalid.
4. The console window shows the live status of all instances; the web API endpoints listed below are served at the `WebApiURL` configured in `settings.json` (default `http://127.0.0.1:5050`).

If you like this project and wish to support me, you may donate to the following address (Ethereum/BSC/Polygon/Fantom/Harmony etc)
    
    0x9172ff7884CEFED19327aDaCe9C470eF1796105c
    
If you have any suggestion or feedback, please feel free to raise an issue in GitHub.

Currently only the following has been implemented for, if you have any tokens to suggest please feel free to raise an issue as well.
- WFTM-TOMB (TSHARE)
- WFTM-YEL (YEL)
- WBNB-MOMA (MOMA)

Please refer to the examples found in the sample settings files.  
Default web API can be accessed from the following (URL can be changed in settings.json file)
- http://127.0.0.1:5050/api/instance
- http://127.0.0.1:5050/api/summary
- http://127.0.0.1:5050/api/log/all/{instance_name}
- http://127.0.0.1:5050/api/log/process/{instance_name}
