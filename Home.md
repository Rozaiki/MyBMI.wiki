Welcome to the MyBMI wiki!
<?php
/*
Template Name: BMI Calculator Page
*/

get_header(); ?>

<div id="primary" class="content-area">
    <main id="main" class="site-main" role="main">
        <?php
        while ( have_posts() ) : the_post();

            get_template_part( 'template-parts/content', 'page' );

            // Add the BMI Calculator iframe here
            echo '<div class="bmi-calculator-container">';
            echo '<iframe src="https://yourusername.github.io/repository-name/" width="100%" height="400" frameborder="0"></iframe>';
            echo '</div>';

            // If comments are open or we have at least one comment, load up the comment template.
            if ( comments_open() || get_comments_number() ) :
                comments_template();
            endif;

        endwhile; // End of the loop.
        ?>
    </main><!-- #main -->
</div><!-- #primary -->

<?php
get_sidebar();
get_footer();