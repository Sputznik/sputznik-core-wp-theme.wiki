Currently the theme has a predefined list of google fonts located in the file /lib/google-fonts.php

### Load more google fonts in customize section
To override the predefined set or to add your own google font, use the filter 'sp_list_google_fonts'. 
For example:
`add_filter( 'sp_list_google_fonts', function( $fonts ){`
	`$fonts[] = array(`
		`'slug'	=> 'noto',`
		`'name'	=> 'Noto Serif',`
		`'url'	=> 'Noto+Serif'`
	`);`
	`return $fonts;`
`});`