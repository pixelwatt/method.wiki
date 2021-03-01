### `Method_Layout::array_to_ul( $array )`

This method takes an indexed array and builds the HTML for an unordered list, with each array item having its own list item. Please be aware that $array is first passed through the maybe_unserialize() function (to support passing unserialized post meta to the method). The contents of each array index are passed through esc_html().

***

#### Example:

The following code...

    $my_array = array( 'one', 'two', 'three' );
    $this->html .= $this->array_to_ul( $my_array );

Would add the following HTML...

    <ul><li>one</li><li>two</li><li>three</li></ul>