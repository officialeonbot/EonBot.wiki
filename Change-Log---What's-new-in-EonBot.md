**[BOT] v1.4.0-beta-4**
* Setting to activate bot generated price to latest market price after open order cancel;
* Setting that enables the bot to use market orders (i.e. use ask/bid prices to place orders);
* Pairs latest cycle data is being sent to GUI;
* Credentials now have separate config file - you can share your main and sub configs without any worry of exposing your private data!
* More info is logged;
* Better local orders saving (to extend GUI's info about orders);
* Improved GUI remote control functionality - now it's possible to upload, download config files, check basic config info, control workflow, etc;
* Improved Telegram module;


**[BOT] v1.4.0**
* Fixed missing currency pair when saving problem;
* Setting to use ask/bid prices instead of last price (e.g. when checking if bot should buy/sell);
* Improved logs printer;
* Stable release;


**[GUI]v1.4.0-beta-5**
* Binance Time now sorts according to the sell date
* Added 'Use ask/bid prices instead of last price' setting
* Fixed files loading bug when path is changed
* In SubConfig Editor Pingpong display fixed
* In SubConfig Editor Basic display fixed


**[GUI] v1.4.0-beta-3**
* Added new settings to the main-config and sub-config
* Added auth-config editor!
* You're now able to download and send files through Remote Control!
* Fixed currencies searching bug
* Added Binance trading history! (It's premature version so please be cautious and be patient!)
* Removed some settings from Remote Control config

**[GUI] v1.4.0-beta-4**
* Re-added removed settings from remote-config.json and editor
* Removed unnecessary settings from remote-config.json and editor
* Added DCA limit (30) and API limit (20)
* Some saving bug fixes
* Trading Limit bug fix
* Changed some styles

**[BOT] v1.4.0-beta-3**
* BB strategy improvements
* BB bug (that caused bot crashes) fix
* General logging improvement
* Better manual orders handling

**[BOT] v1.4.0-beta-2**
* Fixed unexpected bot crash when printing info to log files
* Fixed RollerCoaster order placing with min profit sell price problem
* Fixed funds checker bug
* Improved inter cycle info saving
* Improved logging system

**[GUI] v1.4.0-beta-2**
* Reverted the change - Sub Config Editor now shows only pairs that you have selected
* Fixed spelling of word 'AUTHENTICATION'
* Trading Limits are now saved and shown correctly
* APP when starts is now in correct size
* Added warning messages to 'APP SETTINGS' and 'SUB CONFIG EDITOR'
* Candle stick sizes are now shown according to the exchange
* Rollercoaster Delay setting is now shown only when Buy Strategy is selected as Rollercoaster
* Bag Buster is now being saved to main config correctly
* Currencies now do not loose filters if they were refreshed

**[GUI] v1.4.0-beta**
* Automatic currencies retrieval;
* Added logo to the top left of the screen;
* Added settings 'Refresh Info Delay','Select Exchange','API KEY' and 'SECRET' to gather information from exchange and extract trading history.
* Added settings for Custom candles periods, EMA/SMA sizes;
* Added settings for enabling/disabling buying or selling;
* Added settings for minimum profit and rollercoaster delay after order;
* Logo is displayed as an icon;
* Bittrex and Poloniex Trading History(Binance coming this week);
* Merged 'Path to' settings to one;
* Main config editor and sub config editor is now split in different parts;
* Market currencies tab was moved to Main Config editor tab;
* Currencies now can be filtered by name,ticker,change,price and volume;
* Sub configs editor now contains all currencies, they don't have to be selected in main-config;
* GUI is now resizable in right,left and bottom;
* Bag buster is now disabled by default;
* Fixed error causing sub configs being 'malformed';
* Removed auto saving from APP Settings and Market Currencies;
* GUI Remote Control Password are now being covered by '*';
* Subconfigs folder is being created in selected paths to configs;
* Configs are now being saved in a readable format;
* Changed color pallate;(edited)

**[Bot] v1.4.0-beta-1**
* Minimal profit setting;
* Setting to delay RollerCoaster order placing by x seconds;
* Errors, orders and general cycle info will be logged in separate files;
* Additional order confirmation layer, after which notifications are sent with more detailed info;
* Orders are identified by their strategies;
* Setting to completely enable or disable selling/buying;
* Better external trades handling;
* Custom candles periods, EMA/SMA sizes;
* Additional layers to confirm if data returned by the exchange is correct;
* Empty spaces removal from credentials data;
* Fixed/improved all exchanges backend logic;
* Configs saving to a properly formatted json file;
* More detailed error messages;
* Request rates limiting;
* Automatic currencies retrieval;(edited)

**[BOT] v.1.3.4**
* Fixed bot buy price re-generation on sell cycle bug, which, when coin value dropped below min tradable amount and then got quickly above it, made bot use new buy price with the old sell price (sometimes causing sell on loss);
* If sell price is lower than buy price, in logs buy price is going to be used as a minimum 'sell price';
* Min tradable amount is included in pair logs;

**[BOT] v1.3.3**
* Fixed concurrent data store problem that caused bot crashes;
* Improved RollerCoaster data logging;
* Currencies list improvements;

**[BOT] v1.3.2**
* Fixed sub-configs strings formatting functionality;
* Minor logging fixes;

**[BOT] v1.3.1**
* Updated Binance currencies;
* Improved settings checking (only active settings are checked)

**[GUI] v1.3.1**
* Updated Binance currencies;
* Added Settings descriptions to the Wiki;
* Fixed remote control Authorization bugs;
* Changed position of Sell On Loss percentage slider; 
* Added button to create a subconfig folder;
* Added Log to Console setting in Main Config editor;
* Fixed Pingpong input displayal in Sub Config editor;(edited)

**[GUI] v1.3.0**
* Updated currencies;
* New settings that lets user customize strategies more(trends, indicators);
* Steep and Spark strategies merged into one (now called Spark);
* New 'Basic' strategy settings;
* New 'RollerCoaster' strategy settings; 
* App is now fully resizable; 
* Wiki added with initial 'How to' and 'Strategy' descriptions;
* Currency volumes displayal in Currencies tab;
* Subconfig trading_limit fix;
* Default folder 'configs' is used if you don't select a path;
* Remote Control config editor's checkboxes bug fixed;
* Trading History added new Columns - 'Sell Price' and 'Profit'
* Changed how Saving works;(edited)

**[BOT] v1.3.0**
* Updated currencies;
* Bot data print to stdout;
* Removed exchange API keys count limit;
* New settings that lets user customize strategies more(trends, indicators);
* Steep and Spark strategies merged into one (now called Spark);
* New 'Basic' strategy, that uses latest ticker data for price generation;
* New 'RollerCoaster' strategy;
* Improved settings checker / formatter;
* If enabled use last ticker price when buying price is not found in trade history;
* Auto open orders cancel (with custom delay);(edited)

**[GUI] v1.0.0**
* Initial stable release
**[BOT] v1.1.0**
* Removed navbar and sidebar shadings;
* Changed currencies selection page;
* Pingpong settings moved to subconfigs editor(not available in main config editor);
* Remote control dashboard will now cache connection data.(After closing GUI it will dissappear again);
* Added menu bar and moved close button to it;
* Added support for all exchange counter currencies (e.g. ETH, USDT);
**[BOT] v1.1.1**
* Fixed gui-settings.json bug that the file wasn't found;
**[BOT] v1.1.2**
* Bug fix - Trading limits now are being saved;
**[BOT] v1.2.0**
* Added more settings to Remote Control config;
* Added notifications sounds whenever you get an response from an server;
* Added Trading History tab (BETA);
* Changed Radio buttons appearance;
* Changed Select Folder buttons appearance;
* Changed Font Size and spacing between letters;
* Added RC server status bar at the bottom of the GUI;
* Changed GUI color pallete;
* Renamed "Changelog" to "Information";
* Renamed "Settings editor" to "Configuration";
* Intergrated Binance exchange and its currencies to the GUI;
**[BOT] v1.2.1**
* Updated Poloniex and Bittrex currencies;(edited)