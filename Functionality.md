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
