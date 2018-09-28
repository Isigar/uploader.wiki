PHP Code:

```php
    protected function createComponentClassic()
    {
        /**
         * Use defaults or edit options
         */
        $options = new ClassicOptions();
        $p = $this;
        $this->classic->setOptions($options);
        $this->classic->setFileType(new CompositeProduct());
        $this->classic->onUpload[] = function ($file) use ($p) {
            if ($images = $this->classic->process($file)) {
                $p->flashMessage("Successfully uploaded!", "success");
                $p->redrawControl("flashMessage");
            } else {
                $p->flashMessage("Failed!", "danger");
                $p->redrawControl("flashMessage");
            }
        };
        return $this->classic;
    }
```

Options:
```php
    private $name_trans;
    private $submt_trans;
    private $help_text;
    private $max_size_over_trans;
    private $max_size;
    private $file_type;
    private $required_trans;

    private $only_images;
    private $only_images_trans;
```