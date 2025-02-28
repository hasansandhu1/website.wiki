Welcome to the website wiki!`<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.7.2/css/all.min.css"
        integrity="sha512-Evv84Mr4kqVGRNSgIGL/F/aIDqQb7xQ2vcrdIwxfjThSH8CSR7PBEakCr51Ck+w+/U6swU2Im1vVX0SVk9ABhg=="
        crossorigin="anonymous" referrerpolicy="no-referrer" />
    <title>NeoReach</title>
    <style>
        * {
            padding: 0;
            margin: 0;
            box-sizing: border-box;
            font-family: sans-serif;
        }

        .body {
            overflow: hidden;
        }

        .navbar {
            width: 100%;
            height: 52px;
            background-color: white;
            box-shadow: 0px 0px 20px #F3F4F6;
            position: sticky;
            padding: 1px;
            display: flex;
            justify-content: space-between;
            z-index: 10;
        }

        .a {
            width: 220px;
            height: 100%;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .a1 {
            width: 500px;
            /* margin-left: 50px; */
            height: 100%;
            display: flex;
            justify-content: space-evenly;
            position: relative;
            align-items: center;
        }

        .a2 {
            width: 220px;
            height: 100%;
            display: flex;
        }

        .a3 {
            width: 150px;
        }

        .a4 {
            font-size: 12px;
            cursor: pointer;
            position: relative;

        }

        .aa4 {
            font-size: 12px;

        }

        .a5 {
            width: 50px;
            height: 100%;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .a6 {
            width: 140px;
            height: 100%;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .a7 {
            width: 111px;
            height: 38px;
            border-radius: 10px;
            background-color: #01d2b9;
            display: flex;
            justify-content: center;
            align-items: center;
            transition: 0.5s;
            cursor: pointer;
        }

        .a7:hover {
            background-color: black;
        }

        .a8 {
            font-size: 11px;
            font-weight: 600;
            color: white;
            transition: 0.5s;
        }

        .a7:hover .a8 {
            color: #01d2b9;
        }

        .a9 {
            width: 0px;
            position: absolute;
            top: 15px;
            left: 0;
            opacity: 0;
            height: 15px;
        }

        .a4:hover .a9 {
            transition: 0.5s;
            opacity: 1;
            width: 50px;
        }

        .a10 {
            width: 0px;
            /* width: 50px; */
            position: absolute;
            top: 15px;
            left: 5px;
            opacity: 0;
            height: 15px;
        }

        .a4:hover .a10 {
            transition: 0.5s;
            opacity: 1;
            width: 50px;
        }

        .a11 {
            width: 0px;
            /* width: 50px; */
            position: absolute;
            top: 15px;
            left: 10px;
            opacity: 0;
            height: 15px;
        }

        .a4:hover .a11 {
            transition: 0.5s;
            opacity: 1;
            width: 50px;
        }

        .a11 {
            width: 0px;
            /* width: 50px; */
            position: absolute;
            top: 15px;
            left: -5px;
            opacity: 0;
            height: 15px;
        }

        .a4:hover .a11 {
            transition: 0.5s;
            opacity: 1;
            width: 50px;
        }

        .a12 {
            width: 0px;
            /* width: 50px; */
            position: absolute;
            top: 15px;
            left: 13px;
            opacity: 0;
            height: 15px;
        }

        .a4:hover .a12 {
            transition: 0.5s;
            opacity: 1;
            width: 50px;
        }

        .a13 {
            width: 0px;
            /* width: 50px; */
            position: absolute;
            top: 15px;
            left: -8px;
            opacity: 0;
            height: 15px;
        }

        .a4:hover .a13 {
            transition: 0.5s;
            opacity: 1;
            width: 50px;
        }

        .b {
            width: 600px;
            position: absolute;
            height: 400px;
            background-color: rgb(255, 255, 255);
            top: 120px;
            left: -90px;
            opacity: 0;
            transition: 0.5s;
            visibility: hidden;
            display: flex;
        }

        .a4:hover .b {
            opacity: 1;
            top: 100px;
            visibility: visible;
        }

        .b1 {
            width: 600px;
            position: absolute;
            height: 400px;
            background-color: rgb(255, 255, 255);
            top: 120px;
            left: -180px;
            opacity: 0;
            display: flex;
            transition: 0.5s;
            visibility: hidden;
        }

        .a4:hover .b1 {
            opacity: 1;
            top: 100px;
            visibility: visible;
        }

        .b2 {
            width: 600px;
            position: absolute;
            height: 400px;
            background-color: rgb(255, 255, 255);
            top: 120px;
            left: -265px;
            display: flex;
            opacity: 0;
            transition: 0.5s;
            visibility: hidden;
        }

        .a4:hover .b2 {
            opacity: 1;
            top: 100px;
            visibility: visible;
        }

        .b3 {
            width: 600px;
            position: absolute;
            display: flex;
            height: 400px;
            background-color: rgb(255, 255, 255);
            top: 120px;
            left: -360px;
            opacity: 0;
            transition: 0.5s;
            visibility: hidden;
        }

        .a4:hover .b3 {
            opacity: 1;
            visibility: visible;
            top: 100px;
        }

        .b4 {
            width: 600px;
            position: absolute;
            display: flex;
            height: 400px;
            background-color: rgb(255, 255, 255);
            top: 120px;
            left: -440px;
            opacity: 0;
            visibility: hidden;
            transition: 0.5s;
        }

        .a4:hover .b4 {
            opacity: 1;
            visibility: visible;
            top: 100px;

        }

        .b5 {
            width: 50%;
            height: 100%;
        }

        .b6 {
            width: 100%;
            height: 25%;
            padding: 1px;
        }

        .b7 {
            width: 40px;
            margin-left: 20px;
            margin-top: 25px;
        }

        .b8 {
            display: inline-block;
            margin-left: 20px;
            vertical-align: top;
            margin-top: 26px;
            font-size: 11px;
            font-weight: 600;
            transition: 0.5s;
        }

        .b6:hover .b8 {
            color: #00C8AF;
        }

        .b9 {
            margin-left: 83px;
            margin-top: -24px;
            font-size: 11px;
        }

        .c {
            width: 100%;
            /* height: 520px; */
            border: 1px solid;
            background-color: #ffffff;
            display: flex;
            /* height: max-content; */
            justify-content: end;
            /* overflow-x: hidden; */
            padding-top: 140px;

        }

        .c1 {
            width: 361px;
            /* padding: 10px; */
            border: 1px solid;

        }

        .c2 {
            width: 770px;
            /* width: max-content; */
            height: 365px;
            border: 1px solid;
            overflow: hidden;
        }

        .c3 {
            width: 300px;
            height: 80px;
            border: 1px solid;
        }

        .c4 {
            font-size: 30px;
            line-height: 40px
        }

        .c5 {
            width: 360px;
            height: 120px;
            border: 1px solid;
            margin-top: 20px;
        }

        .c6 {
            line-height: 30px;

        }

        .c7 {
            width: 170px;
            height: 60px;
            border: 1px solid;
            margin-top: 12px;
            padding: 1px;
            position: relative;
            cursor: pointer;
        }

        .c8 {
            width: 170px;
            margin-top: 18px;
        }

        .c9 {
            width: 155px;
            height: 48px;
            border-radius: 7px;
            background-color: #00C8AF;
            position: absolute;
            top: 0;
            transition: 0.7s;
            padding: 1px;
        }

        .c7:hover .c9 {
            background-color: black;
        }

        .c10 {
            text-align: center;
            margin-top: 15px;
            color: white;
            font-size: 13px;
            font-weight: 600;
            transition: 0.7s;
        }

        .c7:hover .c10 {
            color: #00C8AF;
        }

        .c2 {
            width: 770px;
            /* width: max-content; */
            position: relative;
            border: 1px solid;
        }

        .d {
            width: 150px;
            position: absolute;
            top: 0px;
        }

        .d1 {
            width: 350px;
            top: 0px;
            left: 40px;
            position: absolute;
        }

        .d2 {
            width: 160px;
            position: absolute;
            left: 100px;
            top: 0px;
        }

        .d3 {
            width: 75px;
            left: 12px;
            top: 150px;
            position: absolute;
        }

        .d4 {
            width: 160px;
            left: 267px;
            top: 30px;
            position: absolute;
        }

        .d5 {
            width: 160px;
            position: absolute;
            top: 280px;
            left: 53px;
        }

        .d6 {
            width: 40px;
            position: absolute;
            top: 292px;
            left: 214px;
        }

        .d7 {
            width: 50px;
            position: absolute;
            top: 255px;
            left: 255px;
        }

        .d8 {
            position: absolute;
            width: 12px;
            transform: rotate(-22deg);
            top: 257px;
            left: 303px;
        }

        .d9 {
            width: 700px;
            height: 110px;
            position: absolute;
            border: 1px solid;
            left: 200px;
            top: 170px;
            display: flex;
            justify-content: space-between;
        }

        .d10 {
            background-image: url(./image/card-boy@2x.png);
            width: 84px;
            background-position: center;
            background-size: cover;
        }

        .d11 {
            background-image: url(./image/card-girl@2x.png);
            width: 84px;
            background-position: center;
            background-size: cover;
        }

        .e {
            width: 10px;
            height: 10px;
            border-radius: 100%;
            background-color: white;
            margin-left: 67px;
            margin-top: 9px;
            position: relative;
        }

        .has {
            width: 100%;
            height: 200%;
            background-color: #00C8AF;
        }

        .e1 {
            position: absolute;
            top: -4px;
            left: 2.6px;
            width: 10px;

        }

        .e2 {
            width: 340px;
            top: 0px;
            left: 430px;
            position: absolute;
        }

        .e3 {
            width: 230px;
            height: 24px;
            overflow: hidden;
            border: 1px solid black;
            position: absolute;
            border-radius: 20px;
            background-color: #75DFFC;
            left: 477px;
            top: 153px;
            position: relative;
        }

        .e4 {
            width: 125px;
            top: -1.3px;
            position: absolute;

        }

        .e5 {
            width: 100%;
            height: 1.5px;
            background-color: black;
            position: absolute;
            right: 0;
            top: 11px;
            position: relative;
        }

        .e6 {
            width: 100%;
            position: absolute;
            top: -4px;
        }

        .e7 {
            width: 60px;
            position: absolute;
            top: 85px;
            left: 490px;
        }

        .e8 {
            width: 7px;
            height: 7px;
            background-color: white;
            border-radius: 100%;
            position: absolute;
            top: 82px;
            left: 546px;
        }

        .ee{
            width: 57px;
            height: 60px;
            /* border: 1px solid; */
            position: absolute;
            top: 75px;
            left: 640px;
            display: flex;
            /* flex-direction: column; */
            flex-wrap: wrap;
            gap: 7.5px;
            
        }

        .e9 {
            width: 8px;
            height: 8px;
            border-radius: 100%;
            border: 1px solid black;
        }
        .e10 {
            width: 8px;
            height: 8px;
            border-radius: 100%;
            background-color: #00C8AF;
        }
        .e11 {
            width: 8px;
            height: 8px;
            border-radius: 100%;
            background-color: #FF9792;
        }
        .e12 {
            width: 8px;
            height: 8px;
            border-radius: 100%;
            border: 1px solid black;
        }
        .e13 {
            width: 8px;
            height: 8px;
            border-radius: 100%;
            background-color: #00C8AF;
        }
        .e14 {
            width: 8px;
            height: 8px;
            border-radius: 100%;
            border: 1px solid black;
        }
        .e15 {
            width: 8px;
            height: 8px;
            border-radius: 100%;
            background-color: #EC91FC;
        }
        .e16 {
            width: 8px;
            height: 8px;
            border-radius: 100%;
            border: 1px solid black;
        }
        .e17 {
            width: 8px;
            height: 8px;
            border-radius: 100%;
            border: 1px solid black;
        }
        .e18 {
            width: 8px;
            height: 8px;
            border-radius: 100%;
            background-color: #00C8AF;
        }
        .e19 {
            width: 8px;
            height: 8px;
            border-radius: 100%;
            background-color: black;
            opacity: 0;
        }
        .f{
            position: absolute;
            width: 60px;
            top: 80px;
            left: 710px;
        }
        .f1{
            width: 240px;
            height: 250px;
            border-radius: 100%;
            /* border: 1px solid; */
            position: absolute;
            top: 60px;
            left: 471px;
            overflow: hidden;
        }
        .f2{
            width: 250px;
            margin-top: 165px;
        }




























    </style>
</head>

<body>
    <div class="navbar">
        <div class="a">
            <img class="a3" src="./image/logo.svg" alt="">
        </div>
        <div class="a1">
            <div class="a4">
                <p class="aa4">Solutions</p>
                <img class="a9" src="./image/underline@2x.png" alt="">
                <div class="b">
                    <div class="b5">
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                    </div>
                    <div class="b5">
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                    </div>
                </div>
            </div>

            <div class="a4">
                <p class="aa4">Strategy</p>
                <img class="a9" src="./image/underline@2x.png" alt="">
                <div class="b1">
                    <div class="b5">
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                    </div>
                    <div class="b5">
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                    </div>
                </div>
            </div>
            <div class="a4">
                <p class="aa4">Resources</p>
                <img class="a10" src="./image/underline@2x.png" alt="">
                <div class="b2">
                    <div class="b5">
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                    </div>
                    <div class="b5">
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                    </div>
                </div>
            </div>
            <div class="a4">
                <p class="aa4">Pricing</p>
                <img class="a11" src="./image/underline@2x.png" alt="">
                <div class="b3">
                    <div class="b5">
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                    </div>
                    <div class="b5">
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                    </div>
                </div>
            </div>
            <div class="a4">
                <p class="aa4">Case Studies</p>
                <img class="a12" src="./image/underline@2x.png" alt="">
                <div class="b4">
                    <div class="b5">
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                    </div>
                    <div class="b5">
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                        <div class="b6">
                            <img class="b7" src="./image/menuicon-services.gif" alt="">
                            <p class="b8">Managed Services</p>
                            <p class="b9">Full service influencer marketing campaigns.</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <div class="a2">
            <div class="a5">
                <p class="a4">Login
                    <img class="a13" src="./image/underline@2x.png" alt="">
                </p>
            </div>
            <div class="a6">
                <div class="a7">
                    <p class="a8">GET STARTED</p>
                </div>
            </div>
        </div>
    </div>

    <div class="c">
        <div class="c1">
            <div class="c3">
                <h1 class="c4">Get Real ROI from Influencer Marketing</h1>
            </div>
            <div class="c5">
                <p class="c6">An influencer marketing agency blending top creators, innovative technology, and deep
                    market insights to achieve transparent, measurable success at any budget.</p>
            </div>
            <div class="c7">
                <img class="c8" src="./image/cta-patternbg-lrg@2x.png" alt="">
                <div class="c9">
                    <p class="c10">LEARN MORE</p>
                </div>
            </div>
        </div>
        <div class="c2">
            <img class="d" src="./image/circle-orange@2x.png" alt="">
            <div class="d9">
                <div class="d10">
                    <div class="e">
                        <img class="e1" src="./image/card-check.svg" alt="">
                    </div>
                </div>
                <div class="d11">
                    <div class="e">
                        <img class="e1" src="./image/card-check.svg" alt="">
                    </div>
                </div>
                <div class="d10">
                    <div class="e">
                        <img class="e1" src="./image/card-check.svg" alt="">
                    </div>
                </div>
                <div class="d11">
                    <div class="e">
                        <img class="e1" src="./image/card-check.svg" alt="">
                    </div>
                </div>
                <div class="d10">
                    <div class="e">
                        <img class="e1" src="./image/card-check.svg" alt="">
                    </div>
                </div>
                <div class="d11">
                    <div class="e">
                        <img class="e1" src="./image/card-check.svg" alt="">
                    </div>
                </div>
            </div>
            <img class="d1" src="./image/hero-base1@2x.png" alt="">
            <svg class="d2" xmlns="//www.w3.org/2000/svg" viewBox="0 0 188.0802 122.28851">
                <defs>
                    <mask id="home-hero-dline1">
                        <path class="dline-mask"
                            d="M187.8302,68.39485C72.3363,104.151,64.827,8.07834,94.99221.75157,126.03444-6.78822,181.36653,72.40525.25,122.03851"
                            style="fill: none; stroke: white; stroke-linecap: round; stroke-linejoin: round; stroke-width: 2px; stroke-dashoffset: 1e-05; stroke-dasharray: none;">
                        </path>
                    </mask>
                </defs>
                <g mask="url(#home-hero-dline1)">
                    <path class="dline-line"
                        d="M187.8302,68.39485C72.3363,104.151,64.827,8.07834,94.99221.75157,126.03444-6.78822,181.36653,72.40525.25,122.03851"
                        style="fill:none;stroke:#212121;stroke-linecap:round;stroke-linejoin:round;stroke-width:0.5px;stroke-dasharray:6">
                    </path>
                </g>
            </svg>

            <svg class="d3" xmlns="//www.w3.org/2000/svg" viewBox="0 0 92.75093 185.97144">
                <defs>
                    <mask id="home-hero-dline2">
                        <path class="dline-mask"
                            d="M85.0507.25c-10.06726,20.98945-28.19184,84.16846-10.304,99.64536C111.9943,132.12262,88.7443-9.96613,22.691,59.78955c-51.3711,54.25052.9437,111.58914,19.0832,126.18189"
                            style="fill: none; stroke: white; stroke-linecap: round; stroke-linejoin: round; stroke-width: 2px; stroke-dashoffset: 1e-05; stroke-dasharray: none;">
                        </path>
                    </mask>
                </defs>
                <g mask="url(#home-hero-dline2)">
                    <path
                        d="M85.0507.25c-10.06726,20.98945-28.19184,84.16846-10.304,99.64536C111.9943,132.12262,88.7443-9.96613,22.691,59.78955c-51.3711,54.25052.9437,111.58914,19.0832,126.18189"
                        style="fill:none;stroke:#212121;stroke-linecap:round;stroke-linejoin:round;stroke-width:0.5px;stroke-dasharray:6">
                    </path>
                </g>
            </svg>
            <img class="d4" src="./image/talk-bubble@2x.png" alt="">
            <img class="d5" src="./image/talk-bubble@2x.png" alt="">
            <svg class="d6" xmlns="//www.w3.org/2000/svg" viewBox="0 0 47.49336 8.4467">
                <defs>
                    <mask id="home-hero-dline3">
                        <path class="dline-mask" d="M47.24336.25C28.96794,5.90794,13.39635,8.265.25,8.1952"
                            style="fill: none; stroke: white; stroke-linecap: round; stroke-linejoin: round; stroke-width: 2px; stroke-dashoffset: 0; stroke-dasharray: none;">
                        </path>
                    </mask>
                </defs>
                <g mask="url(#home-hero-dline3)">
                    <path d="M47.24336.25C28.96794,5.90794,13.39635,8.265.25,8.1952"
                        style="fill:none;stroke:#212121;stroke-linecap:round;stroke-linejoin:round;stroke-width:0.5px;stroke-dasharray:6">
                    </path>
                </g>
            </svg>
            <img class="d7" src="./image/bullhorn@2x.png" alt="">
            <img class="d8" src="./image/horn-lines.svg" alt="">
            <img class="e2" src="./image/hero-base2@2x.png" alt="">
            <div class="e3">
                <div class="e5">
                    <img class="e6" src="./image/search-dots.svg" alt="">
                </div>
                <img class="e4" src="./image/search-bar@2x.png" alt="">
            </div>
            <div class="e8"></div>
            <img class="e7" src="./image/graph-up.svg" alt="">
            <div class="ee">
                <div class="e9"></div>
                <div class="e19"></div>
                <div class="e19"></div>
                <div class="e19"></div>
                <div class="e10"></div>
                <div class="e11"></div>
                <div class="e19"></div>
                <div class="e19"></div>
                <div class="e12"></div>
                <div class="e13"></div>
                <div class="e14"></div>
                <div class="e19"></div>
                <div class="e15"></div>
                <div class="e16"></div>
                <div class="e17"></div>
                <div class="e18"></div>
            </div>
            <img class="f" src="./image/circle-pink@2x.png" alt="">
            <div class="f1">
                <img class="f2" src="./image/graph-wave@2x.png" alt="">
            </div>
        </div>
    </div>























    <!-- <a hr  ef="https://www.facebook.com/neoreach" target="_blank"><i class="fab fa-facebook"></i></a>
    <a href="https://www.twitter.com/neoreach" target="_blank"><i class="fab fa-twitter"></i></a>
    <a href="https://www.instagram.com/neoreach" target="_blank"><i class="fab fa-instagram"></i></a>
    <a href="https://www.linkedin.com/company/neoreach" target="_blank"><i class="fab fa-linkedin"></i></a> -->
</body>

</html>`
