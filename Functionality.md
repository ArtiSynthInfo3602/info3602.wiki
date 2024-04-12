# Our Complex Queries 
1. 
```
$args = array(
    'post_type' => 'weekly_challenges',
    'posts_per_page' => -1,
    'meta_query' => array(
        array(
            'key' => 'challenge_theme',
            'value' => get_current_week_theme(),
            'compare' => '='
            
        ),
    ),
    'date_query'     => array(
        array(
            'after'     => '7 days ago', // Posts that are 7 days old or newer
            'inclusive' => true,
        ),
    ),
);
```
This query retrieves all posts of the 'weekly_challenges' type, where the 'challenge_theme' custom field matches the current week's theme, and the posts are published within the last 7 days.

2. 
```
 $args = array(
        'post_type' => 'artwork_submissions',
        'posts_per_page' => 5,
        'orderby' => 'date',
        'order' => 'DESC',
    );
    $query = new WP_Query($args);
```

This query retrieves up to 5 posts of the 'artwork_submissions' type, ordered by their publication date in descending order (newest first).

3.

```
 $activity_args = array(
                            'author' => $current_user->ID,
                            'posts_per_page' => 10,
                            'post_status' => 'any'
                        );
                        $activity_query = new WP_Query($activity_args);

```

This query retrieves up to 10 posts authored by the current user, regardless of their status.


4.

```
$args = array(
        'post_type' => 'artists',
        'posts_per_page' => 1,
        'orderby' => 'rand',
    );
    $query = new WP_Query($args);

    if ($query->have_posts()) {
        while ($query->have_posts()) {
            $query->the_post();
            echo '<div class="featured-artist">';
            the_post_thumbnail();
            echo '<h3>' . get_the_title() . '</h3>';
            the_content();
            echo '</div>';
        }
    } else {
        echo '<p>No artists found.</p>';
```
This Query is intended to work as a short code to display artist.

5.

```

$category_posts_count = array();
$categories = get_categories();
foreach ($categories as $category) {
    $category_posts_count[$category->name] = count(get_posts(array(
        'author'        => $current_user->ID,
        'category'      => $category->term_id,
        'posts_per_page'=> -1
    )));
}

```
This query allows users (logged in) to view post by category on the dashboard.

6.

```

$active_posts_args = array(
    'author'         => $current_user->ID,
    'orderby'        => 'comment_count',
    'order'          => 'DESC',
    'posts_per_page' => 5
);
$active_posts_query = new WP_Query($active_posts_args);

```
This query allows users (logged in) to view most active post by comments.



# Our User Roles

- Viewer: just an observer of everything on the website.

- Artist: A verified artist who can post content, weekly challenges, comment and rate others post.

- Moderator: Verify no out of context posts are made.