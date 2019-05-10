Normally, when a background image is defined to a Divi module (like section, row. column or module) Divi tries to adapt the background image to cover up the entire element and keep the original proportion of the image applied. It's important to understand that background image is not a real element/content on your pages unlike the Image module or other images you add as a real content after a specific sentence or a specific content. The background image is a style for an element that is applies to the entire Divi module and background image cannot resize the module where it is applied to. It happens exactly the opposite. If the module changes its size the background gets resized according to the module size. Divi does not reduce/crop the original size of the background image, so the original full-size image always gets applied to the modules. You might ask: "Why my background image gets cropped when I apply it to a module?".

Let's look at an examples to understand how it works. By default, Divi puts the background images in the center position of the modules and expands or reduces the image to cover up the module size. The aspect ratio of the background image does not change to avoid squeezing or stretching the original image. For example, here is what happens when you try to apply 100x100px background image to the text module with 100x150px size:

https://imgur.com/TEA3nam

​
As you can see the aspect ratio of the module is efferent than the background image aspect ratio. The width of two items are the same but the height is different, so the image needs to be re-scaled proportionally to keep the aspect ratio of the image. Everything that is outside of the module gets hidden. That's the basic idea. The default behavior of the background image module can be changed. You can choose to locate the background image on the top left, or on the bottom right. Here are all the available options under the background image settings:

​https://imgur.com/wtJrneh

​
​
Note: The background parameters are not available if you enable Parallax effect.

This also might look differently as you resize your browser's window or check the page on different screen sizes because all Divi modules support responsive mode and the aspect ratio of modules changes on different screens. For example, on big screens the text might take only 1 or 2 lines, but on small screens it will take more lines and the module will be bigger. This means the background image will be re-scaled to cover up the whole module.

We recommend using pattern-based background image or an image where the important part is paced at the center. In other cases you can play with the variations of the background image settings to get the desired result. 