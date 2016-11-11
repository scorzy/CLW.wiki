Allow you to draw custom bar (same type of ram and space)

**execbar** number or script with optional parameters    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;custom bar, if the first value return is a value between 0-100, it will use that number for a bar.    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Use bar_height and bar_width to control the bar.    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;example: &nbsp;${execbar 33} &nbsp;  ${execbar echo 75}

**bar_height**    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Bar height, 0 = auto

**bar_width**    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Bar width, 0 = auto