Modal Form Support For ChaiScript

You can send form by `Player.sendForm(int formid, BaseForm form, fun(string) -> any)`
The callback will be called when user submit the form, and the parameter is a json string(depends on the form type)

3 types of forms:
1. ModalForm(std::string title, std::string modal, std::string button1, std::string button2)
2. CustomForm(std::string title) `CustomForm.add(BaseControl)`
3. SimpleForm(std::string title, std::string content) `CustomForm.add(string)`

For custom form
* LabelControl(std::string text)
* InputControl(std::string text, std::string placeholder, std::string defaultValue)
* SliderControl(std::string text, float min, float max, float step, float defaultValue)
* StepsControl(std::string text, int defaultValue)
* DropdownControl(std::string text, int defaultValue)
