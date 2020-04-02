# Overview
The Epic Search Window (ESW) is a P21-integrated window that allows you to search Carrier’s Epic part reference service and return a list of parts to your P21 order. The ESW contains most of the functionality available using the HVACPartners Epic web-service.

The available features will depend on your company policies. The full ESW feature-set includes:
1. searching for parts by model number,
2. searching for parts by serial number,
3. viewing warranty and entitlement information,
4. viewing and recalling search history,
5. performing a quick part search,
6. filtering BOM parts using a text filter,
7. viewing P21 availability for all Epic parts,
8. suggesting newer or older parts in your inventory based on part supersession data,
9. building a cart and adding the cart to a P21 order,
10. tagging all cart items with sales package, electrical, and serial data for display on P21 forms, and
11. creating items on-the-fly if the part does not exist in P21.

# Known Limitations
* The ESW is not a replacement for C10. Epic is only updated once per month. Therefore, there may some instances where C10 shows a newer part than the Epic supersession history. Carrier is developing a C10 API which may alleviate this issue in the future (long term planning goal at least 12+ months out.)
* Items may be returned to P21 without cost or sell pricing. This can happen for non-stock items and items created on-the-fly. Order entry personnel must check and verify all costing and sell pricing before finalizing the order.

# Launching the ESW
The exact method of launching the ESW depends on how your P21 administrator builds the Dynachange rule into your P21 installation. In general, there will be a button on your order entry screen that opens the ESW. Be sure to fill in all required fields in your order header before launching the ESW. 

NOTE: The ESW will launch even if the header required fields are not complete. This will allow you to perform a quick search in Epic without intending to return anything to P21. However, if you were to try to return your cart from ESW to P21, without the header completed, P21 will throw numerous errors as it tries to add the items.

![Figure 1](https://github.com/tjarosz-stdair/CarrierIntegrationAddOns_Documentation/blob/master/Documentation/Images/Image_UserGuide_Figure01.png)
Figure 1: The Epic Search Button in the P21 Order Entry Header.

# General Use
The main ESW window has several key functional areas shown below:

![Figure 2](https://github.com/tjarosz-stdair/CarrierIntegrationAddOns_Documentation/blob/master/Documentation/Images/Image_UserGuide_Figure02.png)
Figure 2: The main Epic Search Window after executing a model search.

1. Search by Model: Allows you to search Epic for a model number. You can enter a partial model number. To execute the search, click the search button or press the Enter key while the cursor is in the text box.
	 
2. Search by Serial: Searches the Service Bench service for a serial number. If a model number exists for that serial, it will automatically populate in the Model Number search text box and execute a model search. If enabled by your administrator, Warranty Information will also be available in the menu area (3).
	 
3. Menu: The menu will populate based on your search. It allows you to change your sales package selection, view warranty information (if enabled) and filter the Bill of Materials by application group.
	 
4. Detail Pane: Based on your search, the detail pane will switch between Sales Packages, Parts Lists, Part History or Warranty Information. The example above shows the sales package selection pane.
	 
5. Search History: Allows you to view your past searches. You can narrow your history by Model Searches, Serial Searches and Sales Package Selections. This feature allows you to get recall a particular search if, for example, you exit the ESW but a customer needs an additional part and you need to get back to where you left off quickly. 
	 
6. Part Search: Allows you to search Epic by part number and add parts to your ESW cart. You can search by partial part numbers. P21 availability will be included in the search results. Any part added to your cart from this window will not be tagged with sales package, electrical or serial information.
	 
7. Cart Toolbar: Allows you to manipulate your ESW cart. The available options will change based on the active detail pane.

## Searching by Model Number
As shown in Figure 2, after entering a model number and executing the search, you should select an available sales package in the detail pane by checking the box next to the desired package. If no sales packages are returned, try making your model number more generic. For example, rather than searching for 24ABB324A0030000 (which will return 0 sales packages), you could remove the last 7 digits and search for 24ABB324A (which will return 8 sales packages). Conversely, if too many sales packages are returned, try making your model search a bit more specific. 
After selecting a sales package, the detail pane will display the Bill of Materials (BOM) as shown below.

![Figure 3](https://github.com/tjarosz-stdair/CarrierIntegrationAddOns_Documentation/blob/master/Documentation/Images/Image_UserGuide_Figure03.png)
Figure 3: The main Epic Search Window after selecting a sales package. 

1. Menu: The menu now shows available part application groups and defaults to the “Critical” group.
	 
2. Text Filter: The text filter applies to the currently selected BOM menu group. The filter applies to both the part number and description. Enter some text to filter the BOM list. The text filter persists even when you change menu selections. Be sure to clear your filter if no parts are displayed in the detail pane. It is recommended to first change to the “BOM” group before applying a filter so that you are searching within the entire BOM.
	 
3. Detail Pane: The detail pane now displays the Bill of Materials based on the BOM menu group selected. The text color has specific meaning: 
   * Green Text = Part exists in P21 and is in stock.
   * Blue Text = Part exists in P21 but is not in stock.
   * Black Text = Part does not exist in P21. If you select a part like this to be returned to P21, if enabled by your administrator, the part will be created on-the-fly.

   The columns and their functionality are:
   * a. Item: The item number assigned to the part. (Correlates to drawings/diagrams.)
   * b. Part Number: The official Epic part number. 
     * If a part is an assembly and the assembly has sub-components, then when hovering over the part number, a hand is displayed and you can click on the part number to “drill-down” into the sub-components. To return to the main model search, use the “Back” button (5) in the header area.
   * c. Part Description: The official Epic part description.
		i. If the part description is too large and is truncated. You can click on the truncated description to view the full description in a pop-up. When hovering over a truncated description the mouse cursor should turn into a hand.
   * d. Qty: The quantity required for this sales package. This is the quantity that will be added to the cart and returned to P21. You cannot edit this quantity until the item is added onto a P21 order. 
     * **CAUTION:** _some large commercial equipment may have multiple high-value items. For example, some equipment may have 2 identical compressors and therefore the quantity returned to P21 will be 2. If your customer only wants 1 compressor, you will have to edit the quantity after you add the cart to the P21 order._
   * e. Hist?: If the part has a supersession history, this column will display “Y”, otherwise it will display “N”. You can click on any “Y” value to view the part’s supersession history.
   * f. DI: Stands for Drawing Indicator. If there is a value in this column, you can click on the value to retrieve the drawing diagram.
   * g. P21 Avail?: Shows the quantity available for sale in P21. The quantity available is for your entire organization, not your specific branch. You may still need to transfer the part to fill the order.
   * h. WU?: Click on the WU link to request where used information for the part. 
     * **CAUTION:** _if you click WU for a very common part, the resulting list could contain hundreds of thousands of results and could take several (30+) seconds to retrieve. The mouse cursor will turn to the “wait cursor” (hourglass or spinning circle) while the where used data is being retrieved and processed._
		 
4. The results indicator will show the current number of items displayed out of the total number of items in the Bill of Materials.
	 
5. The back button only becomes available after a subsequent search or drill-down into an assembly. Click on the back button to return to the original model search.
	 
6. The sig chart button only displays if the model has an available significance chart. 

## Searching by Serial Number
To search by serial number, enter a serial number in the “Search by Serial Number” text box and click “Search” or press enter. If serial data is found in the Service Bench database, the model number will be displayed and a model search is automatically executed. In some cases, the registered model number will return multiple sales packages. You must select the sales package to view the BOM. In other cases, the registered model number will be too specific and return 0 sales packages. In that case, try to remove a few digits from the end of the populated model number and try to run the model search again. If you run subsequent model searches, you will be asked “Do you want to clear warranty information?” If you choose “Yes”, then the warranty information will be retained and each part added to your cart is tagged with the serial information. If you choose “No”, then the warranty information will be cleared and parts added to your cart will not be tagged with any serial data.

![Figure 4](https://github.com/tjarosz-stdair/CarrierIntegrationAddOns_Documentation/blob/master/Documentation/Images/Image_UserGuide_Figure04.png)
Figure 4: The main Epic Search Window after executing a Serial Number search.

1. The Serial Search textbox. Enter your serial number and press enter or click “Search”.
2. The Model number will be populated if that data exists. You may also see a “Discrete Model Number” which will include more specific model data or sales package information.
3. If found, the model number will automatically be populated and the model search will execute.
4. If enabled by your administrator, then you can view the warranty entitlement information by selecting “Warranty Info” in the menu.

There are multiple tabs available in the Warranty Info pane and they only appear if data is found for that tab. To avoid miss-interpretation of the provided warranty information, contact your warranty department for guidance. Common tabs you may see are:
1. Warranty Overview: Contains basic warranty information such as branch, shipped date, policy codes and descriptions, etc.
2. Entitlements: Contains a detailed breakdown of the entitlements. Entitlements may be grouped by current homeowner, subsequent homeowner and default.

![Figure 5](https://github.com/tjarosz-stdair/CarrierIntegrationAddOns_Documentation/blob/master/Documentation/Images/Image_UserGuide_Figure05.png)
Figure 5: The Warranty Overview tab when viewing Warranty Info in the Detail Pane.

## Building a Cart
When viewing parts in the detail pane, simply check the box next to the part to add it to your cart. The number of items in your cart will update in the Cart Toolbar.

![Figure 6](https://github.com/tjarosz-stdair/CarrierIntegrationAddOns_Documentation/blob/master/Documentation/Images/Image_UserGuide_Figure06.png)
Figure 6: The Detail Pane after selecting parts into the cart.

1. Use the checkboxes to put parts into your cart.
2. The “Items in Cart” indicator will update when parts are checked or unchecked.
3. Click “View Cart” to view the contents of your cart.
4. Click “Add Cart to P21” to return the contents of your cart to your P21 order.
5. Click “Check All” to add all visible items to your cart. This is not recommended for a large list especially if multiple items have supersession history. Click “Uncheck All” to remove all checked items in the current list from your cart.
6. Click “Clear Cart” to remove every part from your cart regardless if the part is in the current list.

## Returning your Cart to P21
You can click “Add Cart to P21” at any time to close the ESW. If your cart contains parts, each part will be added as an entry in the P21 order lines. If an item does not exist, and item creation is enabled, the item will be created on-the-fly. If item creation is disabled, or item creation failed, you will receive a pop-up explaining which parts were not added to the order. You should record those part numbers and then add them to your P21 order manually.

## Viewing Supersession History
Supersession History (SH) can be viewed by clicking a “Y” value in the BOM “Hist?” column. Only one part in the SH can be selected at a time. If a part is already checked and you check a different part in the list, the original item will automatically be unchecked.

![Figure 7](https://github.com/tjarosz-stdair/CarrierIntegrationAddOns_Documentation/blob/master/Documentation/Images/Image_UserGuide_Figure07.png)
Figure 7: Viewing the part Supersession History.

If you select a part in the BOM which meets one of the criteria below, and your administrator has enabled the “Part Suggestions” functionality, then the SH will automatically display with a pop-up warning if:
1. There is an older part in stock. (It is better to liquidate older parts to avoid dead stock.)
2. The part is not in stock but there is a newer part in stock.
3. The part is not in stock and the part is not the newest part in the supersession history.

The Part Suggestions feature will not make any substitutions for you automatically. It will simply display the SH with a pop-up warning and allow you to change the selected part. If you have a valid business case for not following the suggestion, then you can ignore the suggestion and close the SH.

![Figure 8](https://github.com/tjarosz-stdair/CarrierIntegrationAddOns_Documentation/blob/master/Documentation/Images/Image_UserGuide_Figure08.png)
Figure 8: An example of a part suggestion where there is a newer part in stock.

If you choose to substitute an item, when you return to the main BOM list, the original item will be checked and highlighted. You can view the substitution by clicking the “Y” in the “Hist?” column or viewing the cart.

![Figure 9](https://github.com/tjarosz-stdair/CarrierIntegrationAddOns_Documentation/blob/master/Documentation/Images/Image_UserGuide_Figure09.png)
Figure 9: The original BOM item is highlighted indicating a substitution in the cart.

## Recalling a Past Search
You can view and recall a past search by clicking on “Search History” on the main ESW. There are several reasons for which you may want to recall a past search. For example, a customer gives you a serial number and asks for a fan motor. You run your serial search, select the appropriate motor from the BOM and return it to P21. However, in your discussions with the customer, you are then able to up-sell the fan blade for that motor. Instead of asking the customer for the serial information a second time, you can launch the ESW, click “Search History” and select the serial number from your past searches.

You can narrow your history list by unchecking Models, Serial and Sales Packages from the bottom of the window.
To recall a search, select the search action from the list and then click “Run Selected Action”. You can also double-click on the action to immediately recall it.

![Figure 10](https://github.com/tjarosz-stdair/CarrierIntegrationAddOns_Documentation/blob/master/Documentation/Images/Image_UserGuide_Figure10.png)
Figure 10: The Search History Window.

## Performing a Part Search
You can run a quick ad-hoc part search against the Epic database by clicking “Part Search” on the main ESW. In the Part Search window, enter a part number (or partial part number) in the header text box and press enter or click “Search”. The window shows a list of parts that contain the search text. The P21 availability works identically to the BOM window with color-coded text.

NOTE: If you add a part to your cart from this search window, it will not be tagged with sales package, electrical or serial data.

![Figure 11](https://github.com/tjarosz-stdair/CarrierIntegrationAddOns_Documentation/blob/master/Documentation/Images/Image_UserGuide_Figure11.png)
Figure 11: The Part Search Window.
 
Glossary
ESW: Epic Search Window
BOM: Bill of Materials. The list of parts that make up a piece of equipment. When referring to part application groups, the “BOM” group includes every item as opposed to “Electrical” which is a small subset of the BOM.
SH: Supersession History. A chronological listing of parts. The newest part is at the top of the list and the oldest part at the bottom.
