This library can be used as Incoming Call/Video Screen widget with customizable icons, background, etc.
The functions to change images and backgrounds are very simple.

    int image;

    private void setCircularBackGreenImage(image);
    
    private void setCircularBackRedImage(image);

    private void setIconGreenImage(image);

    private void setIconRegImage(image);

    private void setOvalRectangleBoxImage(image);


Include <AcceptOrReject in XML>

Then in JAVA,
        ImageTouchSlider slider = (ImageTouchSlider) findViewById(R.id.slider);

        slider.setOnImageSliderChangedListener(new ImageTouchSlider.OnImageSliderChangedListener() {
            @Override
            public void onChanged() {
                // do something what you want here.
            }
        });

        slider.setOnImageClickListener(new ImageTouchSlider.OnImageClickListener() {
            @Override
            public void onClickChanged() {
                // do something what you want here.
            }
        });


LIBRARY OUTPUT SCREENSHOT:-
![DEMO](https://s15.postimg.org/53zl1da0r/image.jpg)




DEMO SCREEN USING THIS LIBRARY SCREENSHOT:-
![DEMO SCREEN USING THIS LIBRARY](https://s11.postimg.org/5e2i75mf7/layout_2016_12_07_123459.png)