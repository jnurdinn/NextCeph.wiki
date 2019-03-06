# Welcome to the NextCeph wiki!

Here's my documentation I wrote based on my NextCeph App Developement.

Contains on how to mess up with **NextCLoud App**, **Ceph MGR Restful API**, and make simple **Python Restful services**.

Enjoy :)

Additional note :
```
<?php
 include "curl.php";
 $string = file_get_contents("node.json");
 $json = json_decode($string, true);
 /**
 $url = "https://reqres.in/api/users?page=2";
 $request = new NextCurl($url);
 echo ($request->get_request());
 **/
 $mon = array('data'=>$json['mon'],'total'=>0);
 foreach ($mon['data'] as $key=>$value){
  $mon['total']++;
  echo($key."->".$value[0]."<br>");
 }
 if($mon['total'] == 0){
  $mon['total'] = 'No monitor server found';
 }
 echo("MON : \n".$mon['total']."<br>");
 $mgr = array('data'=>$json['mgr'],'total'=>0);
 foreach ($mgr['data'] as $key=>$value){
  $mgr['total']++;
  echo($key."->".$value[0]."<br>");
 }
 if($mgr['total'] == 0){
  $mgr['total'] = 'No manager server found';
 }
 echo("MGR : \n".$mgr['total']."<br>");
 $mds = array('data'=>$json['mds'],'total'=>0);
 foreach ($mds['data'] as $key=>$value){
  $mds['total']++;
  echo($key."->".$value[0]."<br>");
 }
 if($mds['total'] == 0){
  $mds['total'] = 'No metadata server found';
 }
 echo("MDS : \n".$mds['total']."<br>");
 $osd = array('data'=>$json['osd'],'total'=>0);
 foreach ($osd['data'] as $key=>$value){
  foreach ($value as $value){
   $osd['total']++;
   echo($key."->".$value."<br>");
  }
 }
 if($osd['total'] == 0){
  $osd['total'] = 'No OSD server found';
 }
 echo("OSD : \n".$osd['total']."<br>");
?>

<?php
$string = "GLOBAL:\nSIZE        AVAIL       RAW USED     %RAW USED     OBJECTS\n27.0GiB     26.6GiB       327MiB          1.18          14";
$string = str_replace('\n', ' ', $string);
$string = preg_replace('!\s+!', ' ', $string);
$string = explode(" ",$string);
echo ('<br>Size : '.$string[8]);
echo ('<br>Avail: '.$string[9]);
echo ('<br>Raw  : '.$string[10]);
echo ('<br>Usage: '.$string[11].' %');
echo ('<br>Obj  : '.$string[12]);
echo ('<script src="js/Chart.bundle.js"></script>');
echo ('<br>Usage: '.$string[11].' %');
echo ('<canvas id="myChart" width="1000" height="200"></canvas>');
echo ('<script>Chart.defaults.global.legend.display = false; new Chart(document.getElementById("myChart"),{"type":"doughnut","data":{"labels":["Used","Unused"],"datasets":[{"label":"My First Dataset","data":['.$string[11].','.(100-$string[11]).'],"backgroundColor":["rgb(52, 196, 33)","rgb(81, 89, 80)"]}]}});</script>');

echo ('<canvas id="chartjs-2" width="1000" height="100"></canvas><script>new Chart(document.getElementById("chartjs-2"),{"type":"horizontalBar","data":{"labels":["Usage in %"],"datasets":[{"label":"Ceph","data":['.$string[11].'],"fill":true,"backgroundColor":["rgba(52, 196, 33, 0.2)"],"borderColor":["rgb(52, 196, 33)"],"borderWidth":1}]},"options":{"scales":{"xAxes":[{"ticks":{"beginAtZero":true, "suggestedMax": 100}}]}}});</script>');
/**
- needs to check quorum status by using 'prefix'->'quorum_status'
**/
?>
```