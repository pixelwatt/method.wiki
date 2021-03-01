### `Method_Layout::build_footer()`

This is an abstract method that should be included in the theme-specific layout class that extends Method_Layout. In this method, you'll set up the footer that appears on the bottom of every page.

***

#### Example:

    protected function build_footer() {
        $this->scripts .= '
            <script>
                // Javascript supporting the footer goes here.
            </script>
        ';
        $this->html .= '
            <!-- Footer HTML goes here -->
        ';
        return;
    }