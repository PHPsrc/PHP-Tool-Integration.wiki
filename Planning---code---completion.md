# Planning - Code - Completion

Code completion should be extendable by registered project types. There may be code completion support for projects themselves. Some projects may build their own registries on top of the eclipse plugins. So there should be a way to declare code completion in php that will be more clever than PHPDoc annotations.

Example:

    /**
     * @param string $key
     * @return !\MyVendor\$key
     */
    public function get($key)....
    
    $foo = get('Bar');
    $foo->|    <-- will assume \MyVendor\Bar


A good proposal should be discussed in a more open audience. Mail to phpdoc author was sent.