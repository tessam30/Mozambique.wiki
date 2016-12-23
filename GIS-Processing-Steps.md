1. Download the spatial data from the DHS (mzge61fl/MZGE61FL.shp)  
2. Download the FEWS Net Livelihood zones from their web [portal](https://www.fews.net/shapefiles).  
3. Ensure both data are set to the same projected coordinate system (WGS_1984_UTM_Zone_36S).  
4. Run the ```Intersect``` tool to compute a geometric intersection of the input features. This appends the livelihood zone information to the latitude and longitude cluster offsets.    
<img src="https://raw.githubusercontent.com/tessam30/Mozambique/master/Documentation/Intersect_anlalysis.PNG" width="400" height="400" /> 
5. Open the new attribute table in ArcMap and export the combined data as a text file.  
6. Open the text file in your statistical software of choice.  