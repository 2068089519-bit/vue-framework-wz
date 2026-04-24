<template>
  <div class="sidebar">
    <nav class="sidebar-nav">
      <ul class="nav">
        <template v-for="item in routes">
            <router-link tag="li"  class="nav-item nav-dropdown"  v-if="!item.hidden&&item.children&&item.children.length>0" :to="item.path+''+item.children[0].path" disabled>

             
                <div class="nav-link nav-dropdown-toggle" @click="handleClick"><Icon :type="item.icon" color="white"/>{{ item.name}}  </div>
                   <ul class="nav-dropdown-items">
                     <li class="nav-item" v-for="child in item.children" v-if='!child.hidden' @click="addActive">
                        <!-- <router-link :to="child.path+'/'+item.children[0].path" class="nav-link" ><i class="icon-puzzle"></i> {{ child.name}} </router-link> -->
                        <router-link :to="item.path+'/'+child.path+'/'+child.children[0].path" class="nav-link" v-if="!child.hidden&&child.children" ><Icon :type="child.icon" color="white" />{{ child.name}} </router-link> 


                         <router-link :to="item.path+'/'+child.path" class="nav-link" v-else="!child.children" ><Icon :type="child.icon"  color="white" /> {{ child.name}} </router-link> 



                   </li>
                   </ul>
               </router-link>

        <li class="nav-item" v-if="!item.hidden&&!item.children">
          <router-link  :to="item.path" class="nav-link" exact><Icon :type="item.icon" color="white" />{{ item.name}} </router-link>
        </li>

        </template>
</ul>
    </nav>
  </div>
</template>

<script>

    export default {
      name: 'SidebarItem',
      props: {
        routes: {
          type: Array
        }
      },
      methods: {
            handleClick (e) {
              e.preventDefault()
              e.target.parentElement.classList.toggle('open')
            },
            addActive(e){
               e.preventDefault()
              e.target.parentElement.parentElement.parentElement.classList.add('open')
            }
        },
        mounted(){
                console.log(this.routes)
        }
    }
</script>

<style rel="stylesheet/scss" lang="scss" scoped>
    .wscn-icon {
        margin-right: 10px;
    }
    .hideSidebar .menu-indent{
        display: block;
        text-indent: 10px;
    }
    
    .nav-dropdown-items {
        max-height: 0;
        overflow: hidden;
        transition: max-height 0.4s cubic-bezier(0.4, 0, 0.2, 1), opacity 0.3s ease;
        opacity: 0;
    }
    
    .open .nav-dropdown-items {
        max-height: 500px;
        opacity: 1;
    }
    
    .nav-dropdown-toggle {
        position: relative;
        transition: all 0.3s ease;
    }
    
    .nav-dropdown-toggle::after {
        content: '';
        position: absolute;
        right: 16px;
        top: 50%;
        width: 0;
        height: 0;
        border-left: 5px solid transparent;
        border-right: 5px solid transparent;
        border-top: 5px solid rgba(255, 255, 255, 0.6);
        transform: translateY(-50%);
        transition: transform 0.3s ease;
    }
    
    .open .nav-dropdown-toggle::after {
        transform: translateY(-50%) rotate(180deg);
    }
    
    .nav-item {
        animation: slideInLeft 0.4s ease forwards;
        opacity: 0;
    }
    
    .nav-item:nth-child(1) { animation-delay: 0.05s; }
    .nav-item:nth-child(2) { animation-delay: 0.1s; }
    .nav-item:nth-child(3) { animation-delay: 0.15s; }
    .nav-item:nth-child(4) { animation-delay: 0.2s; }
    .nav-item:nth-child(5) { animation-delay: 0.25s; }
    .nav-item:nth-child(6) { animation-delay: 0.3s; }
    .nav-item:nth-child(7) { animation-delay: 0.35s; }
    .nav-item:nth-child(8) { animation-delay: 0.4s; }
    
    @keyframes slideInLeft {
        from {
            opacity: 0;
            transform: translateX(-20px);
        }
        to {
            opacity: 1;
            transform: translateX(0);
        }
    }
    
    .nav-dropdown-items .nav-item {
        animation: slideInFromTop 0.3s ease forwards;
    }
    
    @keyframes slideInFromTop {
        from {
            opacity: 0;
            transform: translateY(-10px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }
</style>

