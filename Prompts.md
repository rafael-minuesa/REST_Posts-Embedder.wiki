I have a WordPress plugin made of: 

restpostsembedder.php 
<?php
/**
 * Plugin Name: REST Posts Embedder
 * Description: Embed posts from a specified REST API endpoint.
 * Plugin URI:  https://developer.wordpress.org/
 * Author:      Rafael Minuesa
 * Author URI:  https://www.linkedin.com/in/rafaelminuesa/
 * Version:     1.4
 * Text Domain: restpostsembedder
 * License:     GPL v2 or later
 * License URI: https://www.gnu.org/licenses/gpl-2.0.txt
 *
 * @package restpostsembedder
 */
// Define the namespace
namespace RestPostsEmbedder;

// Disable direct file access
if ( ! defined( 'ABSPATH' ) ) {
	exit;
}

// Activation hook
register_activation_hook(__FILE__, 'rest_posts_embedder_activate');

function rest_posts_embedder_activate() {
    // Perform any necessary setup tasks
    // For example, set default options
    add_option('embed_posts_endpoint', 'https://prowoos.com/wp-json/wp/v2/posts?_embed');
}

// Deactivation hook
register_deactivation_hook(__FILE__, 'rest_posts_embedder_deactivate');

function rest_posts_embedder_deactivate() {
    // Perform any cleanup tasks
    // For example, clear any transients or caches
    delete_transient('rest_posts_embedder_cache');
}

// Uninstall hook
register_uninstall_hook(__FILE__, 'rest_posts_embedder_uninstall');

function rest_posts_embedder_uninstall() {
    // Remove all plugin-related data
    delete_option('embed_posts_endpoint');
    // Remove any custom database tables if created
}

// Include admin functions
require plugin_dir_path( __FILE__ ) . 'admin/functions.php';

// Include shortcode functions
require plugin_dir_path( __FILE__ ) . 'shortcodes/functions.php';

// Register shortcode
add_shortcode( 'posts_embedder', 'rest_posts_embedder' );

================================================
admin/functions.php

<?php

namespace RestPostsEmbedder\Admin;

// Add a settings page
function embed_posts_settings_page() {
    add_options_page(
        'REST Posts Embedder Settings',
        'REST Posts Embedder',
        'manage_options',
        'embed-posts-settings',
        'embed_posts_settings_page_html'
    );
}
add_action('admin_menu', 'embed_posts_settings_page');

// The HTML for the settings page
function embed_posts_settings_page_html() {
    ?>
    <div class="wrap">
        <h1>REST Posts Embedder Settings</h1>
        <form method="post" action="options.php">
            <?php
            settings_fields('embed_posts_settings');
            do_settings_sections('embed_posts_settings');
            ?>
            <table class="form-table">
                <tr valign="top">
                    <th scope="row">REST API Endpoint</th>
                    <td><input type="text" name="embed_posts_endpoint" value="<?php echo esc_attr(get_option('embed_posts_endpoint')); ?>" /></td>
                </tr>
            </table>
            <?php submit_button(); ?>
        </form>
    </div>
    <?php
}

// Register the setting
function embed_posts_settings_init() {
    register_setting('embed_posts_settings', 'embed_posts_endpoint');
}
add_action('admin_init', 'embed_posts_settings_init');

================================================ 

and shortcodes/functions.php 

<?php

namespace RestPostsEmbedder\Shortcodes;

function rest_posts_embedder() {
    $allposts = '';
    $endpoint = get_option('embed_posts_endpoint', 'https://prowoos.com/wp-json/wp/v2/posts?_embed'); // Default to the original URL if not set
    $response = wp_remote_get(add_query_arg(array('per_page' => 5), $endpoint));

    if (!is_wp_error($response) && $response['response']['code'] == 200 && !empty($response['body'])) {
        $remote_posts = json_decode($response['body']);
        foreach ($remote_posts as $remote_post) {
            $fordate = date('jS \of F Y', strtotime($remote_post->modified));
            $thumb_url = '';
            $author_name = '';
            $author_name_url = '';

            if (!empty($remote_post->featured_media) && isset($remote_post->_embedded)) {
                $thumb_url = $remote_post->_embedded->{'wp:featuredmedia'}[0]->media_details->sizes->medium->source_url;
            }
            if (!empty($remote_post->author) && isset($remote_post->_embedded)) {
                $author_name = $remote_post->_embedded->author[0]->name;
                $author_name_url = $remote_post->_embedded->author[0]->source_url;
            }

            $allposts .= '<div class="wrapper">
                                <div class="embed-posts-wrapper">
                                    <article class="embed-posts">
                                        <a href="' . esc_url($remote_post->link) . '" target="_blank">
                                            <h3>' . esc_html($remote_post->title->rendered) . '</h3>
                                        </a>
                                        <small>' . esc_html($fordate) . ', by <a href="' . esc_url($author_name_url) . '" target="_blank">' . esc_html($author_name) . '</small></a>
                                        <p style="margin: 1em 0;">
                                            <a href="' . esc_url($remote_post->link) . '" target="_blank">
                                                <img src="' . esc_url($thumb_url) . '" />
                                            </a>' . $remote_post->excerpt->rendered . '
                                            <a href="' . esc_url($remote_post->link) . '" target="_blank">
                                                <b>Read more ...</b>
                                            </a>
                                        </p>
                                    </article>
                                </div>
                            </div>';
        }
    }

    return $allposts;
}

function display_posts_enqueue_styles() {
    // Define the path to the CSS file
    $css_path = plugin_dir_url( __FILE__ ) . 'assets/css/custom.css';
    
    // Enqueue the CSS file
    wp_enqueue_style( 'display-posts-style', $css_path );
}
add_action( 'wp_enqueue_scripts', 'display_posts_enqueue_styles' ); 
======================================================

Can you suggest improvements?