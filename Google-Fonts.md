Currently the theme has a predefined list of google fonts located in the file **/lib/google-fonts.php**  

### Load more google fonts in customize section 
To override the predefined set or to add your own google font, use the filter 'sp_list_google_fonts'.   
For example:  
```
add_filter( 'sp_list_google_fonts', function( $fonts ){  
	$fonts[] = array(  
		'slug'	=> 'noto',  
		'name'	=> 'Noto Serif',  
		'url'	=> 'Noto+Serif'  
	);  
	return $fonts;  
});
```  

#### How to get the google fonts URL  
For example:  
1. Go to https://fonts.google.com/specimen/Roboto?selection.family=Roboto and select Roboto  
2. Get the href attribute mentioned in <link href="https://fonts.googleapis.com/css?family=Roboto" rel="stylesheet">. In our case it would be https://fonts.googleapis.com/css?family=Roboto.   
3. Copy the string that follows after 'family=' in the href. So in our case it would be 'Roboto'.  


