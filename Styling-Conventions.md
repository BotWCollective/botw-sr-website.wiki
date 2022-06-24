# Styling Conventions
### Custom Properties
* Custom properties should be used over sass variables where possible. They should be declared in the `:root` tag when globally scoped. 
    * _An exception to this is font sizing, which should be declared in the body tag. This allows users to increase the size of all fonts on the page, for accessibility reasons._
* Custom property names should be in the format `--type-subtype-value`. For example `--clr-accent-600` for an accent color of weight 600. 
* Types should be a shorthand for whatever is being stored, for example "clr" for color, "fw" for font weight.
* Sub-types should be human readable. Some properties may need just type and subtype, just type, or just type and value, for example font weight.
* Values should range from 100 to 900, where 900 is the largest, darkest, or heaviest value. `--clr-grey-900` should be black or a similar dark colour.

### Classes and IDs
* IDs should be avoided when possible.
* Class names should be underscore separated, getting more specific from left to right. For example, `header_nav_link`. This allows for the `&` selector to be used in styling:
```scss
.header {
  //some styling
  &_nav {
    //some styling
    &_link {
      //some styling
    }
  }
}
```

### Formatting
* Indenting can help to group styling of the same element, for example pseudo-elements or different states. Care should be taken that nesting does not become overly-specific when it is not required, however.
* Tabs should be two spaces wide and used appropriately. A blank line should separate each complete selector when there is no nesting. 

### Units and Values
* Font sizes should always be in rem and stored in custom properties.
* Most other units should be ems, but ch, %, and other units may be used where appropriate.
* Use of absolute pixel values is discouraged.
* When a value is 0, do not include a unit unless required.
* Colors should be stored as HSL or HSLA values.
* Angles should be measured in deg.

