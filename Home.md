<head>
    <!-- build:css main.css -->
    <link rel="stylesheet" type="text/css" href="css/base.css">	
	<link rel="stylesheet" type="text/css" href="css/link.css">
	<!-- /build -->

    <!-- build:js all.js -->
    <script type="text/javascript" src="js/first.js"></script>
    <script type="text/javascript" src="js/second.js"></script>
    <script type="text/javascript" src="js/third.js"></script>
    <!-- /build -->

</head>

    var gulp        = require('gulp'),
        concat      = require('gulp-concat'),
        minifyCSS = require("gulp-clean-css"),
        processhtml = require('gulp-processhtml');//替换处理压缩合并后的js和css的链接

    gulp.task('concat', function() {
        gulp.src('example/js/*.js').pipe(concat('all.js')).pipe(gulp.dest('app/js'));
    });
    gulp.task('css', function() {
        gulp.src('example/css/*.css').pipe(concat('main.css')).pipe(gulp.dest('app/css'));
    });
    gulp.task('processhtml', function() {
        gulp.src('example/index.html').pipe(processhtml()).pipe(gulp.dest("app"));
    });

    gulp.task('default', ['css','concat','processhtml']);
