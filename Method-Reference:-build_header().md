### `Method_Layout::build_header()`

This is an abstract method that should be included in the theme-specific layout class that extends Method_Layout. In this method, you'll set up the header that appears on every page.

***

#### Example:

    protected function build_header() {
        $this->scripts .= '
            <script>
                // Javascript supporting the header go here.
            </script>
        ';
        $this->html .= '
            <!-- Header HTML goes here -->
        ';
        return;
    }