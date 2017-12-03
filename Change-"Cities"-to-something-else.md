It's actually easy to change the default "Cities" in Jobskee to something else (i.e. "Towns", "Levels", etc)

In this guide, we are changing "Cities" to "Grades" as an example. Here are the steps:

***

Edit **controllers/cities.php**:

On Line 13, change;
```
$app->group('/cities', function () use ($app) {
```
to
```
$app->group('/grades', function () use ($app) {
```
On Line 36, change
```
$xml->channel->addChild('link', BASE_URL . "cities/{$info->id}/{$info->url}");
```
to
```
$xml->channel->addChild('link', BASE_URL . "grades/{$info->id}/{$info->url}");
```
On Line 73, change:
```
$seo_url = BASE_URL ."cities/{$id}/{$name}";
```
to
```
$seo_url = BASE_URL ."grades/{$id}/{$name}";
```


***

Edit **translations/en.ini**:

On Line 15, change:
```
cities = "Cities"
```
to
```
cities = "Grades"
```
On Line 41, change:
```
city = "City"
```
to
```
city = "Grade"
```
On Line 150, change:
```
tbl_city = "City"
```
to 
```
tbl_city = "Grade"
```
On Lines 177-180, change:
```
city_update = "City was successfully updated."
city_new = "New city has been added."
city_delete = "City has been deleted."
city_not_delete = "City could not be deleted as there are jobs associated with it."
```
to
```
city_update = "Grade was successfully updated."
city_new = "New grade has been added."
city_delete = "Grade has been deleted."
city_not_delete = "Grade could not be deleted as there are jobs associated with it."
```

***

Edit **views/default/cities.php**:

On Line 5, change:
```
<h3><?php _e($city->name); ?> <?php echo $lang->t('jobs|jobs'); ?> <a href="<?php _e(BASE_URL ."cities/{$city->id}/{$city->url}/rss"); ?>" target="_blank" class="badge job-rss">RSS</a></h3>
```
to
```
<h3><?php _e($city->name); ?> <?php echo $lang->t('jobs|jobs'); ?> <a href="<?php _e(BASE_URL ."grades/{$city->id}/{$city->url}/rss"); ?>" target="_blank" class="badge job-rss">RSS</a></h3>
```

On Line 33, change:
```
<a href="<?php _e(BASE_URL ."cities/{$city->id}/{$city->url}"); ?>"><?php _e($i); ?></a>
```
to
```
<a href="<?php _e(BASE_URL ."grades/{$city->id}/{$city->url}"); ?>"><?php _e($i); ?></a>
```

On Line 35, change:
```
<a href="<?php _e(BASE_URL ."cities/{$city->id}/{$city->url}/{$i}"); ?>"><?php _e($i); ?></a>
```
to
```
<a href="<?php _e(BASE_URL ."grades/{$city->id}/{$city->url}/{$i}"); ?>"><?php _e($i); ?></a>
```
***

Edit **views/default/header.php**:

On Line 62, change:
```
<li><a href="<?php _e(BASE_URL . "cities/{$cit->id}/{$cit->url}"); ?>"><?php _e($cit->name); ?></a></li>
```
to
```
<li><a href="<?php _e(BASE_URL . "grades/{$cit->id}/{$cit->url}"); ?>"><?php _e($cit->name); ?></a></li>
```
***

Edit **controllers/admin.php**:

On Line 148, change:
```
$app->group('/cities', function () use ($app) {
```
to
```
$app->group('/grades', function () use ($app) {
```
On Line 163, change:
```
$app->redirect(ADMIN_MANAGE . '/cities');
```
to
```
$app->redirect(ADMIN_MANAGE . '/grades');
```
On Line 181, change:
```
$app->redirect(ADMIN_MANAGE . '/cities');
```
to
```
$app->redirect(ADMIN_MANAGE . '/grades');
```
On Line 566, change:
```
$app->group('/cities', function () use ($app) {
```
to
```
$app->group('/grades', function () use ($app) {
```

***

Edit **views/admin/cities.edit.php**:

On Line 32, change:
```
<a type="button" class="btn btn-info btn-xs" title="<?php echo $lang->t('admin|btn_edit'); ?>" href="<?php _e(ADMIN_MANAGE . "/cities/{$cit->id}/edit"); ?>">
```
to
```
<a type="button" class="btn btn-info btn-xs" title="<?php echo $lang->t('admin|btn_edit'); ?>" href="<?php _e(ADMIN_MANAGE . "/grades/{$cit->id}/edit"); ?>">
```

On Line 35, change:
```
<a type="button" class="btn btn-danger btn-xs" title="<?php echo $lang->t('admin|btn_delete'); ?>" href="<?php _e(ADMIN_MANAGE . "/cities/{$cit->id}/delete"); ?>">
```
to
```
<a type="button" class="btn btn-danger btn-xs" title="<?php echo $lang->t('admin|btn_delete'); ?>" href="<?php _e(ADMIN_MANAGE . "/grades/{$cit->id}/delete"); ?>">
```

On Lines 48-49, change:
```
<h4><?php if ($city && $city->name) { echo $lang->t('admin|btn_edit') . "<span class='pull-right'><a href='". ADMIN_MANAGE . '/cities' ."'>". $lang->t('admin|btn_add_new') ."</a></span>"; } else { echo $lang->t('admin|btn_add_new'); } ?></h4>
    <form class="form" role="form" method="post" action="<?php _e(ADMIN_MANAGE . '/cities'); ?>">
```
to
```
<h4><?php if ($city && $city->name) { echo $lang->t('admin|btn_edit') . "<span class='pull-right'><a href='". ADMIN_MANAGE . '/grades' ."'>". $lang->t('admin|btn_add_new') ."</a></span>"; } else { echo $lang->t('admin|btn_add_new'); } ?></h4>
    <form class="form" role="form" method="post" action="<?php _e(ADMIN_MANAGE . '/grades'); ?>">
```

***

Edit **views/admin/header.php**:

On Line 57, change:
```
<li><a href="<?php _e(ADMIN_URL . "cities/{$cit->id}/{$cit->url}"); ?>"><?php _e($cit->name); ?></a></li>
```
to
```
<li><a href="<?php _e(ADMIN_URL . "grades/{$cit->id}/{$cit->url}"); ?>"><?php _e($cit->name); ?></a></li>
```
On Line 66, change:
```
<li><a href="<?php _e(ADMIN_URL); ?>manage/cities"><?php echo $lang->t('link|cities'); ?></a></li>
```
to
```
<li><a href="<?php _e(ADMIN_URL); ?>manage/grades"><?php echo $lang->t('link|cities'); ?></a></li>
```

***
That's it! When you feel a bit more comfortable modifying Jobskee after this, you can follow this same flow to change "Categories" to whatever you prefer as well.


