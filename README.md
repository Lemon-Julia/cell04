# cell04
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Basics</title>
    
    <style>
        
        body {
            background-color: pink;
            font-family: sans-serif;
            margin: 0;
            padding: 20px;
        }


        h1 {
            color: white;
            text-align: center;
            font-size: 3rem;
            margin-top: 40px;
            margin-bottom: 40px;
        }

        
        .shop-container {
            display: flex;
            justify-content: center;
            gap: 50px;
            margin-bottom: 50px;
        }

        /
        .shop-item {
            text-align: center;
        }

       
        .shop-item img {
            width: 250px;
            height: auto;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }

       
        .shop-item a {
            display: block;
            margin-top: 15px;
            color: #333;
            font-weight: bold;
            text-decoration: underline;
        }

       
        hr {
            border: 0;
            height: 2px;
            background-color: white;
            margin: 40px 0;
            width: 100%;
        }

        
        .copyright {
            text-align: right;
            font-style: italic;
            font-family: monospace;
            font-size: 16px;
            color: #333;
            padding-right: 20px;
        }
    </style>
</head>
<body>

    <h1>Welcome to Online Shopping!</h1>

    <div class="shop-container">
        
        <div class="shop-item">
            <img src="shop.jpg" alt="Online Shop 1">
            <a href="https://www.amazon.com" target="_blank">Go to Amazon</a>
        </div>

        <div class="shop-item">
            <img src="shop2.jpg" alt="Online Shop 2">
            <a href="https://www.ebay.com" target="_blank">Go to eBay</a>
        </div>

    </div>

    <hr>

    <div class="copyright">
        © icetsu 2026
    </div>

</body>
</html>
