.tol output


```php
<?php foreach ($fields as $field) { ?>

    <div class="form-group">
        <label class="col-sm-2 control-label" for="input-<?php echo $field; ?>">
            <?php echo ${"entry_" . $field} ?? "entry_" . $field; ?>
        </label>
        <div class="col-sm-10">
            <?php if ($field != 'swiper' && $field != 'latest_random') { ?>
                <input type="text" name="<?php echo $field; ?>" value="<?php echo $$field; ?>"
                       id="input-<?php echo $field; ?>" class="form-control"/>
            <?php } else { ?>
                <input type="checkbox" name="<?php echo $field; ?>" value="1"
                       id="input-<?php echo $field; ?>" class="form-control" <?= ($$field == 1 ? 'checked="checked"' : '') ?> />
            <?php } ?>

        </div>
    </div>
<?php } ?>
```