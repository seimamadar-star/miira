<!DOCTYPE html>
<html>
<head>
    <title>Personal Information Form</title>
    <style>
        body{
            font-family: Arial, sans-serif;
            background:#f5f5f5;
        }

        .container{
            width:400px;
            margin:50px auto;
            padding:20px;
            border:2px solid #999;
            border-radius:10px;
            background:white;
        }

        h3{
            text-align:center;
        }

        label{
            display:block;
            margin-top:10px;
        }

        input[type="text"],
        select,
        textarea{
            width:100%;
            padding:8px;
            margin-top:5px;
            box-sizing:border-box;
        }

        textarea{
            height:100px;
        }

        .buttons{
            margin-top:15px;
            text-align:center;
        }

        button{
            padding:8px 20px;
            margin:5px;
            border:none;
            border-radius:5px;
            cursor:pointer;
        }

        .save{
            background:blue;
            color:white;
        }

        .reset{
            background:gray;
            color:white;
        }
    </style>
</head>
<body>

<div class="container">
    <h3>Personal Information</h3>

    <label>First Name</label>
    <input type="text" placeholder="Enter first name">

    <label>Last Name</label>
    <input type="text" placeholder="Enter last name">

    <label>Select Address</label>
    <select>
        <option>Mogadishu</option>
        <option>Hargeisa</option>
        <option>Galkacyo</option>
        <option>Kismayo</option>
    </select>

    <label>Gender</label>
    <input type="radio" name="gender"> Male
    <input type="radio" name="gender"> Female

    <label>Comments</label>
    <textarea placeholder="Write something here..."></textarea>

    <div class="buttons">
        <button class="save">Save</button>
        <button class="reset" type="reset">Reset</button>
    </div>
</div>

</body>
</html>
