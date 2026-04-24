<template>
  <div class="animated fadeIn">

<Row>
        <Col span="24" >
           
       <div style="" class="doc-header">
          <section class="color-1">

        <p style="z-index:1;position:relative">
          <hover-button type="height" shap="full"> 悬停样式一</hover-button>
          <hover-button type="height" shap="half"> 悬停样式二</hover-button>
          <hover-button type="width"  shap="full"> 悬停样式三</hover-button>
          <hover-button type="width"  shap="half"> 悬停样式四</hover-button> 
          <hover-button type="lean"  > 悬停样式五</hover-button>  
        </p>
      </section>

            <!-- </div> -->
            </div>
            <div style="" class="doc-content">
                <h5>简单悬停样式</h5>

        <p>适合主页跳转等场景使用，简单大方。</p>
        <p>通过设置type为height、width、lean, shap 为full、half 创建不同样式。</p>
        <p>注意父元素需要设置z-index>1 position为relative</p>

            </div>
             
        </Col>

</Row> 
<Row>
        <Col span="24" >
           
           <div style="" class="doc-header">

          <section class="color-4">


          <hover-button type="arrow"  shap="right" icon="arrow-right-c">继续</hover-button>
          <hover-button type="arrow"  shap="left" icon="arrow-left-c">返回</hover-button>


      </section>

            </div>
            <div style="" class="doc-content">
                <h5>简单悬停按钮</h5>

        <p>适合页面跳转及分页场景使用</p>
            </div>
             
        </Col>


     


    </Row> 


    <Row>
        <Col span="24" >
           
           <div style="" class="doc-header">

       <section class="color-5" >

        <p>
          <hover-button type="change"  shap="top" icon="ios-cart">加入购物车</hover-button>
          <hover-button type="change"  shap="top" icon="android-delete">删除</hover-button>
          <hover-button type="change"  shap="top" icon="android-settings">设置</hover-button>
     </p>

        <p>

          <hover-button type="change"  shap="left" icon="ios-cart">加入购物车</hover-button>
          <hover-button type="change"  shap="left" icon="android-delete">删除</hover-button>
          <hover-button type="change"  shap="left" icon="android-settings">设置</hover-button>


        </p>

      </section>

            </div>
            <div style="" class="doc-content">
                <h5>普通悬停按钮</h5>
<p>最常用的几个功能性按钮</p>
            </div>
             
        </Col>





    </Row> 


       <Row>
        <Col span="24" >
           
           <div style="" class="">

      <div class="wrap">
                 <cool-hover-button type="swipe">设置</cool-hover-button>
                 <cool-hover-button type="swipe" shap="out"> 对角滑动</cool-hover-button>
                 <cool-hover-button type="swipe" shap="in">双重滑动</cool-hover-button>
                 <cool-hover-button type="close">对角关闭</cool-hover-button>
                 <cool-hover-button type="zoningin">区域聚焦</cool-hover-button>
                 <cool-hover-button type="corners">四角效果</cool-hover-button>
              </div>
              <div class="wrap">
                 <cool-hover-button type="slice">切片效果</cool-hover-button>
                 <cool-hover-button type="alternate">交替效果</cool-hover-button>
                 <cool-hover-button type="smoosh">平滑效果</cool-hover-button>
                 <cool-hover-button type="overlap" shap="vertical">垂直重叠</cool-hover-button>
                 <cool-hover-button type="overlap" shap="horizontal">水平重叠</cool-hover-button>
                 <cool-hover-button type="collision">碰撞效果</cool-hover-button>

            </div>
            </div>
            <div style="" class="doc-content">
                <h5>炫酷悬停按钮</h5>

        <p>通过设置type为swipe、close、zoningin、corners、slice、smoosh、overlap、collision创建不同样式的按钮，搭配shap 属性使用更佳哦</p>
            </div>
             
        </Col>

    </Row> 




  
  </div>
</template>

<script>
import HoverButton from '@/components/Button/HoverButton';
import CoolHoverButton from '@/components/Button/CoolHoverButton';

export default {
  name: 'social-buttons',
   components: {HoverButton,CoolHoverButton} ,
}
</script>

<style scoped lang="css">
  .btn {
     margin-bottom: 4px;
  }
   .doc-header{
        width:100%;border-bottom:1.5px dashed rgb(6, 40, 115);
        padding-left: 5px;
        padding-top: 5px;

        padding-bottom: 30px;
    }
    .doc-content{
        margin-top:10px;

        margin-bottom:50px;
        padding: 5px;
        line-height: 20px;
    }
      .doc-content p{
      margin-bottom: 5px;
      margin-top: 5px;

    }
    .doc-content h5{
      margin-bottom: 10px;
      margin-top: 10px;

    }
    .showallcode{
            height: 100px;
    }
    .hidecode{
            height: 100%;
    }
    .highlight{
         transition:1000ms ease all;
    }

</style>
