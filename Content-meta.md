Content meta is one serialized array, where we can store any necessary data in product form.
The structure of array.
Here we have only product_video, where we can add additional youtube videos, but we can store anything in content_meta array.
```
    [content_meta] => Array
        (
            [product_video] => Array
                (
                    [0] => Array
                        (
                            [video] => Array
                                (
                                    [2] => desc lv
                                    [1] => desc en
                                )

                            [sort_order] => 4
                        )

                    [1] => Array
                        (
                            [video] => Array
                                (
                                    [2] => desc lv
                                    [1] => desc en
                                )

                            [sort_order] => 2
                        )

                )

        )
```



