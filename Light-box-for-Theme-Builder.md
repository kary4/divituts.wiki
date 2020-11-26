```
body:not(.et-fb-root-ancestor) [class*='et-lb-content'] {
	position:fixed !important;
	visibility:hidden;
	top:0px !important;
	z-index:999999 !important;
	min-height:100% !important;
	transition:all .2s 0s !important;
}

body:not(.et-fb-root-ancestor) [class*='et-lb-content'] .et_pb_row {
	position:relative !important;
	top:50px !important;
}
.et-lb-open {
	visibility:visible !important;
	width:100% !important;
	z-index: 9999 !important;
}
span.et-lb-close {
	font-size:46px !important;
	right:-1vw !important;
	margin-top:-51px !important;
	display:block !important;
	color:#c14d2c; /* COLOR OF THE CLOSING ICON*/
	padding:10px !important;
	cursor:pointer !important;
	font-weight:bold !important;
	font-family:etmodules !important;
	z-index:99999999999999 !important;
	position:absolute !important;
}
body:not(.et-fb-root-ancestor) [class*='et-lb-content']:not(.et-lb-open) {
	transform:scale(.3) !important;
	opacity:0 !important;
}
body:not(.et-fb-root-ancestor) [class*='et-lb-btn'] {
	cursor:pointer !important;
}
```