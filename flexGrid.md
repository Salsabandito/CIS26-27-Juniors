Flexible Box/Flexbox- A CSS layout mode that provides an efficeient way to lay out elements in a container so the elements beahbe predictably when the container is resize or viewed on a different screen sizes.

Flex Container- An element that has the CSS property of display set to flex.
    .items{
        display:flex
    }

Flex Item- A child element of a flex container that is positioned and sized according to various CSS flexbox property.

# Flex Container Properties

Flex-direction- Property that defines the direction of flex items within the contianer using values: row, row-reverse, column, or column-reverse.

Gap- Property that defines the space between flex items.
    gap: 10px;

Justify Content- Propety that justifies the flex items within the container using values: flex-star, flex-end, center, space-between, space-around, space-evenly.

Flex-Wrap- Property that determines if an how flex items wrap onto multiple rows when the container is not wide enough to hold all items, using values: nowrap, wrap, wrap-reverse.

# Flex Item Properties

Flex-basis- Property that sets the inital length of a flex item. The values can be auto, a percentage, or a length unit(px, em, rem)

Flex-grow- Property that sets a proportion that determines how much of the availabe container space should be assigned to the item.

Flex-shrink- Property that sets a proportion that deterimes the item's minimum size. The default is 1, meaning the size should shrink at the same rate as other items when the container width shrinks. A value of 0 means the item should not change sizes when the container shrinks.

# The Flex Property
The shorthand proprty flex specifies flex-grow, flex-shrink, and flex-basis in one line of code.
Ex. flex: 0 1 auto
- Property that.