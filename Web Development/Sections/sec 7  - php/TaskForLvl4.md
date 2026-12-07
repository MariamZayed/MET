
# Lab Task: Courses Table with PHP & HTML

## Requirements:
 * Run via XAMPP: Create a folder inside htdocs (e.g., C:\xampp\htdocs\courses_lab), create index.php, start Apache in XAMPP, and open the page via http://localhost/courses_lab.
 * Array of Arrays: Create a $courses array containing at least 3 courses. Each element should be an associative array with name, level, and hours.
 * Function + if/else: Write a simple function (e.g., getCourseType($hours)) that uses if / elseif / else to classify hours (e.g., Short if < 20, Standard if 20 to 28, and Intensive if > 28).
 * HTML + foreach Output: Display the courses inside a basic HTML <table> using a foreach loop and call your function to display the type for each course.

###  Reference Solution (index.php):
```
<?php
$courses = [
    ["name" => "Web Development", "level" => "Beginner", "hours" => 18],
    ["name" => "Object-Oriented Programming", "level" => "Intermediate", "hours" => 30],
    ["name" => "Database Systems", "level" => "Intermediate", "hours" => 24]
];


?>


<html>
<body>
    <table>
        <tr>
            <th>Course Name</th>
            <th>Level</th>
            <th>Hours</th>
            <th>Type</th>
        </tr>
        <?php foreach ($courses as $course): ?>
            <tr>
                <td><?php echo $course["name"]; ?></td>
                <td><?php echo $course["level"]; ?></td>
                <td><?php echo $course["hours"]; ?> hrs</td>
                <td><?php echo getCourseType($course["hours"]); ?></td>
            </tr>
        <?php endforeach; ?>
    </table>
</body>
</html>
```
