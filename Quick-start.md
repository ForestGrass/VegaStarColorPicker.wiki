### 1. Import the modulte to your project
In Android Studio: File -> New -> Import module...
Source directory: VegaStarColorPicker from distributive

### 2. Add dependency in build.gradle

dependencies {    
    compile project(':VegaStarColorPicker')    
}


## Tutorial

### Show dialog

`
       
       //must by any number
       private static final int VEGA_STAR_COLOR_PICKER_RESULT = 1;

       Intent intent = new Intent(this, VegaStarColorPicker.class);

       startActivityForResult(intent, VEGA_STAR_COLOR_PICKER_RESULT);

`

### Show dialog with some settings

`
        
        Intent intent = new Intent(this, VegaStarColorPicker.class);

        //All of this parameters is optional
        intent.putExtra(VegaStarColorPickerSettingsConst.CURRENT_COLOR_MESSAGE, "Current color:");
        intent.putExtra(VegaStarColorPickerSettingsConst.SELECTED_COLOR_MESSAGE, "Selected color:");
        intent.putExtra(VegaStarColorPickerSettingsConst.SELECT_COLOR_MESSAGE, "Please select color");
        intent.putExtra(VegaStarColorPickerSettingsConst.SELECT_ALPHA_MESSAGE, "Please select alpha");
        intent.putExtra(VegaStarColorPickerSettingsConst.OK_BUTTON_TEXT, "Save");
        intent.putExtra(VegaStarColorPickerSettingsConst.OK_BUTTON_COLOR, "#FFAED581");
        intent.putExtra(VegaStarColorPickerSettingsConst.OK_BUTTON_TEXT_COLOR, "#FF555555");
        intent.putExtra(VegaStarColorPickerSettingsConst.COLOR_ON_START, "#FF000099");

        if (alphaSupport) {
            intent.putExtra(VegaStarColorPickerSettingsConst.ALPHA_SUPPORT, VegaStarColorPickerSettingsConst.ALPHA_SUPPORT_YES);
        } else {
            intent.putExtra(VegaStarColorPickerSettingsConst.ALPHA_SUPPORT, VegaStarColorPickerSettingsConst.ALPHA_SUPPORT_NO);
        }

        startActivityForResult(intent, VEGA_STAR_COLOR_PICKER_RESULT);

`

### For receive user selected color
`

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode == VEGA_STAR_COLOR_PICKER_RESULT) {
            TextView info = (TextView) findViewById(R.id.info);
            if (resultCode == RESULT_OK) {
                int selectedValueAlpha = data.getIntExtra(VegaStarColorPickerResultConst.ALPHA, -1);
                int selectedValueRed = data.getIntExtra(VegaStarColorPickerResultConst.RED, -1);
                int selectedValueGreen = data.getIntExtra(VegaStarColorPickerResultConst.GREEN, -1);
                int selectedValueBlue = data.getIntExtra(VegaStarColorPickerResultConst.BLUE, -1);
                selectedColor = data.getStringExtra(VegaStarColorPickerResultConst.HEX_HTML);
                info.setText("Success select color.\n" +
                        VegaStarColorPickerResultConst.ALPHA + ": " + String.valueOf(selectedValueAlpha) + "\n" +
                        VegaStarColorPickerResultConst.RED + ": " + String.valueOf(selectedValueRed) + "\n" +
                        VegaStarColorPickerResultConst.GREEN + ": " + String.valueOf(selectedValueGreen) + "\n" +
                        VegaStarColorPickerResultConst.BLUE + ": " + String.valueOf(selectedValueBlue) + "\n" +
                        VegaStarColorPickerResultConst.HEX_HTML + ": " + String.valueOf(data.getStringExtra(VegaStarColorPickerResultConst.HEX_HTML)) + "\n" +
                        VegaStarColorPickerResultConst.HEX_CODE + ": " + String.valueOf(data.getStringExtra(VegaStarColorPickerResultConst.HEX_CODE))
                );
                ColorDrawable colorDrawable = new ColorDrawable(Color.argb(
                        selectedValueAlpha, selectedValueRed, selectedValueGreen, selectedValueBlue));
                ((ImageView) findViewById(R.id.resultPreviewColor)).setImageDrawable(colorDrawable);
            } else {
                info.setText("fail");
            }
        }
    }

`
     



