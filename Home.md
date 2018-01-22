<html>
<head>
<title><?php echo $page_title ;?></title>
<style type="text/css">
body { font-family: '微软雅黑'; }
body, ul,li,p{ margin:0; padding:0; }
ul,li { list-style-type: none; }
body { padding-bottom: 50px; background: #ca1001;  }
.wraper { position: relative; margin:0 auto; width: 1920px; height: 900px; background:url('assets/images/newyear/nybg.jpg?4') center top no-repeat; background-size:100% auto;  }
.part1 { position: absolute; top: 160px; left: 870px; padding-top:15px;width: 208px; height: 95px;  background:url('assets/images/newyear/green.png') no-repeat; background-size: 100% auto;}
.part1 p { font-weight: bold; font-size: 25px; line-height: 40px; text-align: center; }
.part2 { position: absolute; width: 300px; height: 85px; line-height: 85px; right: 155px; top: 168px; right:270px; font-size: 30px; font-weight:bold; }
.part3 { position: absolute; left: 130px; top: 280px; width: 1660px; height: 350px;  display: flex; justify-content: center; align-content:center;}
.part3 ul  { height: 350px;  display: flex; flex-wrap: wrap; justify-content: center; align-items:center; }
.part3 ul li { margin: 0 15px; padding-top: 65px; margin-bottom: 15px; width: 270px; height: 95px; text-align: center; background:url('assets/images/newyear/white.png') top left no-repeat; background-size: 100% auto; font-size: 30px; line-height: 65px;}
.part3 ul li p{ line-height: 60px; }
.part3 ul li .p1{ margin-top: 19px; }
#start,#friendStart { position: absolute; top:650px; left:1190px; width: 270px; height: 131px; border: 0; cursor: pointer;}
#start img,#friendStart img { width: 100%; }
.selectDiv { position: absolute; top:200px; left: 1330; }
.jxDiv { position: absolute; top:200px; left: 1130;}
.selectDiv ul,.jxDiv ul { border: 1px solid #a9a9a9; background: #ffffff; }
.selectDiv ul li,.jxDiv ul li { padding-left:15px; height: 35px; line-height: 35px; border-bottom: 1px solid #f5f5f5; }
.selectDiv ul li:hover,.jxDiv ul li:hover { background: #ca1001; color: #fff; cursor: pointer; }
#comSelect,#jxSelect { border:1px solid #a9a9a9; width: 180px; height: 40px; padding-left:15px; background:#ffffff url('assets/images/newyear/arrow.png') 150px 10px no-repeat; cursor: pointer;}
.comName { position: absolute; width: 188px; height: 88px; line-height: 85px; font-size: 30px; font-weight: bold; color: #000; left: 550px; text-align: center; top: 160px; text-align: center;}
.comName img { width: 100%;height:auto; }

</style>
</head>
<body>
<div class="wraper">
	<div class="part1">
		<p class="level"></p>
		<p class="remain"></p>
	</div>
 	<div class="part2">
		<p>
			<span class="now"></span>
			<span class="total"></span>
		</p>
	</div>
	<div class="comName" style="display: none;"><img src="assets/images/newyear/fs.png" /></div>
	<div class="part3">
	 	<ul>
			<li>?</li>
			<li>?</li>
			<li>?</li>
			<li>?</li>
			<li>?</li>
			<li>?</li>
			<li>?</li>
			<li>?</li>
			<li>?</li>
			<li>?</li>

		</ul>
	</div>

    <div class="selectDiv" style="display: none;">
        <input type ='text' id="comSelect" readOnly="true" value='全体' />
       <!--  <input type="hidden" id="cid2" value=""> -->
        <ul style="display: none;">
           	<li data-value="0">全体</li>
			<li data-value="1">粉丝网</li>
			<li data-value="2">文交联合</li>
			<li data-value="3">时交联合</li>
			<li data-value="4">粉丝互动</li>
        </ul>    
    </div>
	<div class="jxDiv" style="display: none;">
	    <input type ='text' id="jxSelect" readOnly="true" value='请选择' />
<!--    <input type="hidden" id="level2" value="">
		 -->		
		 <ul style ="display:none">
			<li data-value="0">请选择</li>
			<li data-value="9">特等奖</li>
			<li data-value="1">一等奖</li>
			<li data-value="2">二等奖</li>
			<li data-value="3">三等奖</li>
			<li data-value="4">惊喜奖</li>
		</ul>
	</div>
	<p id="friendStart" style="display: none;"><img src="assets/images/newyear/start.png"/></p>
	<p id="start"><img src="assets/images/newyear/start.png"/></p>
	<input type="hidden" value="0" id="prize_btn">
</div>
<script type="text/javascript" src="assets/js/jquery-1.11.0.min.js"></script>
<script type="text/javascript" src="assets/js/wow.min.js"></script>
<script type="text/javascript">
$(function(){
	var selectDiv = $('.selectDiv');
	var cid2 =0;
	var level2 = 0;
	var jsDiv = $('.jxDiv');
	$('#comSelect').on('click', function(){
		selectDiv.find('ul').show();
	});
	selectDiv.find('li').on('click', function(){
		$('#comSelect').val($(this).text());
		cid2 = $(this).attr('data-value');
		console.log(cid2)
		//$('#cid2').val(cid2);
		selectDiv.find('ul').hide();
	});

	$('#jxSelect').on('click', function(){
		jsDiv.find('ul').show();
	});
	jsDiv.find('li').on('click', function(){
		$('#jxSelect').val($(this).text());
		level2 = $(this).attr('data-value');
		console.log(level2)

		//$('#level2').val(level2);
		jsDiv.find('ul').hide();
	})



	var myNumber;
	var arr=new Array();
	var code = ['L071','L073','L076','L082','L083','S006','S009','S010','S015','S021','S034','S039','S048',
'S051','H112','H113','H117','H127','H128','H130','H132','H138','H143','H144','H169','W177','W187','W190',
'W194','W207','L072','L074','L075','L077','L078','L079','L080','L081','L084','L085','L086','L087','L088',
'L089','L090','L091','L092','L093','L094','L095','L096','L097','L098','L099','L100','L101','L102','L103',
'L104','L105','L106','L107','L108','L109','S001','S002','S003','S004','S005','S007','S008','S011','S012',
'S013','S014','S016','S017','S018','S019','S020','S022','S023','S024','S025','S026','S027','S028','S029',
'S030','S031','S032','S033','S035','S036','S037','S038','S040','S041','S042','S043','S044','S045','S046',
'S047','S049','S050','H110','H111','H114','H115','H116','H118','H119','H120','H121','H122','H123','H124',
'H125','H126','H129','H131','H133','H134','H135','H136','H137','H139','H140','H141','H142','H145','H146',
'H147','H148','H149','H150','H151','H152','H153','H154','H155','H156','H157','H158','H159','H160','H161',
'H162','H163','H164','H165','H166','H167','H168','H170','H171','H172','H173','H174','H175','W176','W178',
'W179','W180','W181','W182','W183','W184','W185','W186','W188','W189','W191','W192','W193','W195','W196',
'W197','W198','W199','W200','W201','W202','W203','W204','W205','W206','L052','L053','L054','L055','L056',
'L057','L058','L059','L060','L061','L062','L063','L064','L065','L066','L067','L068','L069','L070'];

	 /*随机所有的code并且不重复*/
	  function showRandomNum(num) {
	    var li = "";
	    for(var i = 0; i < code.length; i++){
	      arr[i] = i;
	    }
	    arr.sort(function(){
	      return 0.5 - Math.random();
	    });

	    for(var i = 0; i < num; i++){
	        var index = arr[i];
	        li += "<li><p>"+code[index]+"</p></li>";
	    // li += '<li>'+coding[index]+'</li>';
	    }

	    $(".part3 ul").html(li);
	  }



	var level=3; //N等奖
	var loop=1; //第几轮
	var num = 10;
	if(level==3) {
		$('.level').text('三等奖');
		$('.total').text('共3轮');
		if(loop==1){
			$('.remain').text('30人');
			$('.now').text('第1轮');
		}
	}

	$('#start').click(function(){
		if($("#prize_btn").val() == 0) { 
			//点击开始		
			if(level==3&&loop>3){
				level=2; //二等奖
				loop=1;
				num=8;
			}else if(level==2&&loop>2){
				level=1;//一等奖
				loop=1;
				num=5;
			}else if(level==1&&loop>2){
				level=9;//特等奖
				loop=1;
				num=1;
			}else if(level==9&&loop>4){
				console.log('正常结束，友情奖结束');
			}
			$("#prize_btn").val(1);
			$(this).find("img").attr("src","assets/images/newyear/stop.png?123");
				myNumber = setInterval(function(){
	            showRandomNum(num);
	        }, 30);

		}else {
			//点击停止
			$("#prize_btn").val(0);
	        clearInterval(myNumber);     
			$.ajax({
				url: 'index.php?Newyear/userr/',
				method: 'GET',
				dataType: 'json',
				data: {level:level,lev_num:loop, cid:0,num:num},
				success: function(res){
					loop++;
					//console.log(level,loop)
					$('#comSelect').val('全体');
				    $('#jxSelect').val('请选择');
				    level2 = 0;
				    cid2 =0
					if(level==3) {
						if(loop==4){
							$('.total').text('共2轮');
							$('.level').text('二等奖');
							$('.remain').text('16人');
							$('.now').text('第1轮');
						}
						if(loop==3){
							$('.total').text('共3轮');
							$('.level').text('三等奖');
							$('.remain').text('10人');
							$('.now').text('第3轮');
						}
						if(loop==2){
							$('.total').text('共3轮');
							$('.level').text('三等奖');
							$('.remain').text('20人');
							$('.now').text('第2轮');
						}
					}
					if(level==2) {
						$('.total').text('共2轮');
						if(loop==3){
							$('.level').text('一等奖');
							$('.remain').text('10人');
							$('.now').text('第1轮');
						}
						if(loop==2){
							$('.level').text('二等奖');
							$('.remain').text('8人');
							$('.now').text('第2轮');
						}
					}
					if(level==1) {
						if (loop==2) {
							$('.total').text('共2轮');
							$('.level').text('一等奖');
							$('.remain').text('5人');
							$('.now').text('第2轮');
						}
						if (loop==3) {
							$('.total').text('共4轮');
							$('.level').text('特等奖');
							$('.remain').text('4人');
							$('.now').text('第1轮');
							$('.comName').find('img').attr('src','assets/images/newyear/fs.png').end().show();
						}
					}
					if(level==9) {
						$('.level').text('特等奖');
						$('.total').text('共4轮');
						if(loop==5){
							console.log('loop5')
							$('.level').text('友情奖');
							$('.part3').hide();
							$('.comName').text('').hide();
							$('.remain').text('');
							$('.now').text('');
							$('.total').hide();
							$('.remain').hide();
							$('#start').remove();
							$('.part2').hide();
							$('#friendStart').show();
							$('.selectDiv').show();
							$('.jxDiv').show();
						}
						if(loop==4){
							$('.remain').text('1人');
							$('.now').text('第4轮');
							$('.comName').find('img').attr('src','assets/images/newyear/fshd.png');
						}
						if(loop==3){
							$('.remain').text('2人');
							$('.now').text('第3轮');
							$('.comName').find('img').attr('src','assets/images/newyear/sjlh.jpg');
						}
						if(loop==2){
							$('.remain').text('3人');
							$('.now').text('第2轮');
							$('.comName').find('img').attr('src','assets/images/newyear/wjlh.png');
						}
					}
					console.log(res);
					var result='';
					for(var i=0; i<res.length; i++) {
						result =result+="<li><p>"+res[i][1]+"</p></li>"
					}
					$('.part3 ul').html(result);
				}
			});
			
	       
	        $(this).find("img").attr("src","assets/images/newyear/start.png");
		}	
	});

	$('#friendStart').click(function(){
		console.log('level2:',level2)
		if(level2==0){
			alert('请选择奖项！')
			return false;
		}else{
			$('.part3').show();
			if($("#prize_btn").val() == 0) { 
				$("#prize_btn").val(1);
				$(this).find("img").attr("src","assets/images/newyear/stop.png?123");
					myNumber = setInterval(function(){
		            showRandomNum(num);
		        }, 30);
			}else{
				$("#prize_btn").val(0);
	        	clearInterval(myNumber);
				console.log('level2:',level2,'cid2:',cid2);
			    $.ajax({
					url: 'index.php?Newyear/love/',
					method: 'GET',
					dataType: 'json',
					data: {level:level2,cid:cid2},
					success: function(res){
						console.log(res);
						var result='';
						result ="<li><p>"+res[0][1]+"</p></li>"
						$('.part3 ul').html(result);
						$('#comSelect').val('全体');
					    $('#jxSelect').val('请选择');
					    level2 = 0;
					    cid2 =0
					}
				});
			}
		}
	})
})
</script>

</body>
</html>