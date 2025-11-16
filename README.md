# Chrome Selenium Selector Generator

A Chrome extension that helps developers quickly generate unique Selenium WebElement `@FindBy` annotations for Java Page Object Models. This tool streamlines the process of creating robust web element locators by analyzing clicked elements and automatically generating the most reliable selector strategy.

## Features

- **One-Click Selector Generation**: Simply click on any web element to generate Selenium locators
- **Multiple Selector Strategies**: Generates ID, Name, ClassName, CSS, and XPath selectors
- **Intelligent Ranking**: Automatically recommends the most reliable selector based on uniqueness and stability
- **Instant Clipboard Copy**: The best `@FindBy` annotation is automatically copied to your clipboard
- **Console Output**: View all available selectors and their details in the browser console
- **Toggle On/Off**: Easy-to-use browser icon to enable or disable the extension

## Installation

1. **Download the Extension**
   - Clone this repository or download as ZIP and extract it
   ```bash
   git clone https://github.com/egineering-llc/chrome-selenium-selector-generator.git
   ```

2. **Load in Chrome**
   - Open Google Chrome and navigate to `chrome://extensions`
   - Enable **Developer mode** (toggle in the top-right corner)
   - Click **Load unpacked**
   - Select the extension folder

3. **Activate the Extension**
   - Look for the extension icon in your Chrome toolbar
   - Click the icon to toggle the selector generator on (icon turns colored when active)

## Usage

1. **Enable the Extension**
   - Click the extension icon in your browser toolbar to activate it
   - The icon will change to indicate it's active

2. **Open Developer Console**
   - Right-click on the page you're inspecting
   - Select **Inspect** to open Chrome DevTools
   - Navigate to the **Console** tab

3. **Generate Selectors**
   - With the extension active, click on any element on the webpage
   - The extension will:
     - Generate all possible selectors
     - Log the results to the console
     - Copy the recommended `@FindBy` annotation to your clipboard

4. **Use in Your Code**
   - Paste the copied annotation directly into your Page Object Model class
   ```java
   @FindBy(id="submitButton")
   public WebElement submitButton;
   ```

## How It Works

The extension analyzes each clicked element and generates selectors in the following priority order:

1. **ID** - Most reliable if unique
2. **Name** - Good for form elements
3. **ClassName** - Useful when class is unique
4. **CSS Selector** - Combines tag, ID, class, and attributes
5. **XPath** - Fallback option when others aren't unique

The extension validates each selector's uniqueness and recommends the highest-priority selector that uniquely identifies the element.

### Selector Generation Details

- **ID Selector**: Uses the element's `id` attribute if present
- **Name Selector**: Uses the element's `name` attribute (common in forms)
- **ClassName Selector**: Uses single-class names (skips multi-class elements)
- **CSS Selector**: Constructs a CSS selector from tag name, ID, classes, and name attribute
- **XPath Selector**: Generates a relative or absolute XPath expression based on the element's position in the DOM

## Example Output

When you click an element, the console will display:

```javascript
{
  id: {
    selector: "submitButton",
    tag: '@FindBy(id="submitButton")',
    element: <button id="submitButton">,
    selected: true
  },
  css: {
    selector: "button#submitButton.btn.btn-primary",
    tag: '@FindBy(css="button#submitButton.btn.btn-primary")',
    element: <button>,
    selected: true
  },
  recommendedSelector: '@FindBy(id="submitButton")'
}
```

## Requirements

- Google Chrome (or Chromium-based browser)
- Developer mode enabled in Chrome extensions
- Works on any webpage (HTTP or HTTPS)

## Use Cases

- Creating Selenium Page Object Models
- Speeding up automated test development
- Learning best practices for element selection
- Debugging element locator strategies
- Training teams on Selenium locator hierarchies

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests

## Author

Developed by [E-gineering](https://github.com/egineering-llc)
