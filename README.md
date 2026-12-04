# Ex.06 Book Front Cover Page Design
## Date:20-11-2026

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
```

<!DOCTYPE html>
<html>
<head>
    <title>Book Cover Design</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background-color: #eeeeee;
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        .cover {
            width: 550px;
            height: 780px;
            background-color: #303030;
            color: white;
            position: relative;
            overflow: hidden;
            box-shadow: 0 5px 20px #888;
        }

        .content {
            padding: 40px;
            position: relative;
            z-index: 2;
        }

        .tag {
            font-size: 17px;
            margin-bottom: 12px;
            letter-spacing: 1px;
        }

        .line {
            width: 230px;
            height: 4px;
            background-color: #d97837;
            margin-bottom: 30px;
        }

        h1 {
            font-size: 48px;
            line-height: 1.25;
            margin-bottom: 25px;
        }

        .description {
            font-size: 18px;
            line-height: 1.5;
            font-weight: bold;
        }

        .waves {
            position: absolute;
            top: 330px;
            left: 0;
            width: 100%;
            height: 250px;
            z-index: 1;
        }

        .edition {
            position: absolute;
            bottom: 105px;
            left: 40px;
            color: #ed793b;
            font-size: 22px;
            font-weight: bold;
            z-index: 2;
        }

        .author-photo {
            position: absolute;
            width: 130px;
            height: 145px;
            right: 35px;
            bottom: 75px;
            object-fit: cover;
            z-index: 2;
        }

        .bottom {
            position: absolute;
            bottom: 0;
            width: 100%;
            height: 75px;
            border-top: 4px solid #b96b36;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 40px;
            font-size: 23px;
            font-weight: bold;
            z-index: 3;
        }

        .publisher {
            font-size: 27px;
            text-decoration: underline;
        }

        @media (max-width: 600px) {
            .cover {
                width: 100%;
                height: 700px;
            }

            .content {
                padding: 25px;
            }

            h1 {
                font-size: 36px;
            }

            .bottom {
                padding: 0 25px;
            }
        }
    </style>
</head>

<body>

    <div class="cover">

        <div class="content">

            <p class="tag">EXPERT INSIGHT</p>

            <div class="line"></div>

            <h1>
                Responsive Web
                Design with
                HTML5 and CSS
            </h1>

            <p class="description">
                Develop future-proof responsive websites
                using the latest HTML5 and CSS techniques
            </p>

        </div>

        <!-- Decorative Waves -->

        <svg class="waves" viewBox="0 0 550 250"
             preserveAspectRatio="none">

            <path d="M0 130 C100 10 150 220 270 100
                     S430 20 550 0"
                  fill="none" stroke="#a9d4d9"
                  stroke-width="3" opacity="0.8"/>

            <path d="M0 160 C100 40 180 250 300 110
                     S440 50 550 30"
                  fill="none" stroke="#eeeeee"
                  stroke-width="2" opacity="0.8"/>

            <path d="M0 180 C120 60 180 260 320 130
                     S450 70 550 50"
                  fill="none" stroke="#a9d4d9"
                  stroke-width="2" opacity="0.7"/>

            <path d="M0 200 C100 80 200 250 350 140
                     S460 100 550 70"
                  fill="none" stroke="#ffffff"
                  stroke-width="2" opacity="0.6"/>

        </svg>

        <!-- Edition -->

        <div class="edition">
            Third Edition
        </div>

        <!-- Author Photo -->

        <img src="MyPhoto.png"
             class="author-photo"
             alt="Ben Frain">

        <!-- Bottom Section -->

        <div class="bottom">

            <span>Ben Frain</span>

            <span class="publisher">Packt&gt;</span>

        </div>

    </div>

</body>
</html>
```

## OUTPUT:

![alt text](<Screenshot 2026-12-04 103156.png>)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
