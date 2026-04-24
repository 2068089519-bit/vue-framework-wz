<template>
  <div class="animated fadeIn messages-page">
    <Row :gutter="16">
      <Col :xs="24" :sm="24" :md="8" :lg="6">
        <Card class="message-list-card">
          <p slot="title">
            <Icon type="ios-notifications-outline"></Icon>
            消息列表
          </p>
          <div class="message-list">
            <div 
              v-for="(msg, index) in messages" 
              :key="index" 
              class="message-item"
              :class="{ active: selectedIndex === index }"
              @click="selectMessage(index)"
            >
              <div class="message-avatar">
                <Avatar :style="{background: msg.avatarBg}">
                  <Icon :type="msg.icon" size="20" color="#fff"></Icon>
                </Avatar>
              </div>
              <div class="message-content">
                <div class="message-header">
                  <span class="message-title">{{ msg.title }}</span>
                  <Badge :count="msg.unread" v-if="msg.unread > 0"></Badge>
                </div>
                <p class="message-preview">{{ msg.preview }}</p>
                <span class="message-time">{{ msg.time }}</span>
              </div>
            </div>
          </div>
        </Card>
      </Col>
      <Col :xs="24" :sm="24" :md="16" :lg="18">
        <Card v-if="selectedMessage" class="message-detail-card">
          <p slot="title">
            <Icon :type="selectedMessage.icon"></Icon>
            {{ selectedMessage.title }}
          </p>
          <div class="message-detail">
            <div class="message-info">
              <Tag :color="selectedMessage.tagColor">{{ selectedMessage.category }}</Tag>
              <span class="message-sender">发送者：{{ selectedMessage.sender }}</span>
              <span class="message-time-detail">{{ selectedMessage.time }}</span>
            </div>
            <div class="message-body">
              <p v-for="(paragraph, idx) in selectedMessage.content" :key="idx">{{ paragraph }}</p>
            </div>
            <div class="message-actions" v-if="selectedMessage.actions">
              <Button type="primary" icon="ios-checkmark" @click="handleAction('approve')">
                {{ selectedMessage.actions.approve || '同意' }}
              </Button>
              <Button type="default" icon="ios-close" @click="handleAction('reject')">
                {{ selectedMessage.actions.reject || '拒绝' }}
              </Button>
            </div>
          </div>
        </Card>
        <Card v-else class="message-detail-card empty-card">
          <div class="empty-message">
            <Icon type="ios-mail-outline" size="80" color="#ccc"></Icon>
            <p>请从左侧选择一条消息查看详情</p>
          </div>
        </Card>
      </Col>
    </Row>
  </div>
</template>

<script>
export default {
  name: 'Messages',
  data() {
    return {
      selectedIndex: 0,
      messages: [
        {
          title: '系统通知',
          preview: '系统将于今晚进行维护升级...',
          time: '10分钟前',
          unread: 1,
          icon: 'ios-notifications',
          avatarBg: '#9b59b6',
          category: '系统消息',
          tagColor: 'purple',
          sender: '系统管理员',
          content: [
            '尊敬的用户：',
            '为了给您提供更好的服务体验，系统将于今晚 22:00 - 次日 02:00 进行维护升级。',
            '在维护期间，系统可能会出现短暂的不可用情况，请您提前做好相关工作安排。',
            '给您带来的不便，敬请谅解！',
            '如有任何问题，请联系客服人员。'
          ]
        },
        {
          title: '新订单提醒',
          preview: '您有一个新的订单需要处理...',
          time: '30分钟前',
          unread: 2,
          icon: 'ios-cart',
          avatarBg: '#3498db',
          category: '订单通知',
          tagColor: 'blue',
          sender: '订单系统',
          content: [
            '您有一个新的订单等待处理：',
            '订单编号：ORD20240424001',
            '客户名称：张三',
            '订单金额：¥ 2,580.00',
            '请及时处理该订单。'
          ],
          actions: {
            approve: '确认订单',
            reject: '取消订单'
          }
        },
        {
          title: '审批通知',
          preview: '您有一个待审批的申请...',
          time: '2小时前',
          unread: 0,
          icon: 'ios-document',
          avatarBg: '#27ae60',
          category: '审批通知',
          tagColor: 'green',
          sender: '审批系统',
          content: [
            '您收到一个新的审批申请：',
            '申请类型：请假申请',
            '申请人：李四',
            '申请时间：2024-04-24',
            '申请内容：因家中有事，需请假一天。',
            '请您及时审批。'
          ],
          actions: {
            approve: '同意',
            reject: '拒绝'
          }
        },
        {
          title: '安全提醒',
          preview: '检测到异常登录行为...',
          time: '昨天',
          unread: 1,
          icon: 'ios-lock',
          avatarBg: '#e74c3c',
          category: '安全提醒',
          tagColor: 'red',
          sender: '安全系统',
          content: [
            '安全提醒：',
            '我们检测到您的账户在以下时间和地点有异常登录行为：',
            '时间：2024-04-23 18:30',
            '地点：北京市朝阳区',
            '设备：Windows PC',
            '如果这不是您本人操作，请立即修改密码并联系客服人员。'
          ]
        },
        {
          title: '活动通知',
          preview: '新用户专享活动已上线...',
          time: '3天前',
          unread: 0,
          icon: 'ios-gift',
          avatarBg: '#f39c12',
          category: '活动通知',
          tagColor: 'orange',
          sender: '运营团队',
          content: [
            '亲爱的用户：',
            '感谢您一直以来的支持！',
            '为了回馈新老用户，我们特别推出了新用户专享活动：',
            '1. 新用户注册即可获得 100 积分奖励',
            '2. 首次下单享受 8 折优惠',
            '3. 邀请好友注册双方各得 50 积分',
            '活动时间：2024-04-01 至 2024-04-30',
            '快来参与吧！'
          ]
        }
      ]
    }
  },
  computed: {
    selectedMessage() {
      return this.messages[this.selectedIndex]
    }
  },
  methods: {
    selectMessage(index) {
      this.selectedIndex = index
      if (this.messages[index].unread > 0) {
        this.messages[index].unread = 0
      }
    },
    handleAction(action) {
      const actionText = action === 'approve' ? '已同意' : '已拒绝'
      this.$Message.success(actionText)
    }
  }
}
</script>

<style scoped lang="css">
.messages-page {
  background-color: #f5f7fa;
}

.message-list-card {
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
  border-radius: 8px;
}

.message-list-card >>> .ivu-card-head {
  background: linear-gradient(135deg, #9b59b6 0%, #8e44ad 100%);
  color: white;
  border-radius: 8px 8px 0 0;
}

.message-list {
  max-height: 70vh;
  overflow-y: auto;
}

.message-item {
  display: flex;
  padding: 16px;
  border-bottom: 1px solid #f0f0f0;
  cursor: pointer;
  transition: all 0.3s ease;
}

.message-item:hover {
  background-color: #f8f5fc;
  transform: translateX(5px);
}

.message-item.active {
  background: linear-gradient(90deg, #f8f5fc 0%, #ffffff 100%);
  border-left: 4px solid #9b59b6;
}

.message-avatar {
  margin-right: 12px;
}

.message-content {
  flex: 1;
  min-width: 0;
}

.message-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 4px;
}

.message-title {
  font-weight: 600;
  color: #333;
  font-size: 14px;
}

.message-preview {
  color: #999;
  font-size: 12px;
  margin: 0 0 4px 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.message-time {
  color: #bbb;
  font-size: 11px;
}

.message-detail-card {
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
  border-radius: 8px;
  min-height: 70vh;
}

.message-detail-card >>> .ivu-card-head {
  background: linear-gradient(135deg, #9b59b6 0%, #8e44ad 100%);
  color: white;
  border-radius: 8px 8px 0 0;
}

.message-info {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 16px;
  padding: 16px 0;
  border-bottom: 1px solid #f0f0f0;
  margin-bottom: 20px;
}

.message-sender {
  color: #666;
  font-size: 14px;
}

.message-time-detail {
  color: #999;
  font-size: 13px;
}

.message-body {
  line-height: 2;
  color: #333;
  font-size: 14px;
}

.message-body p {
  margin-bottom: 12px;
  text-indent: 2em;
}

.message-actions {
  margin-top: 30px;
  padding-top: 20px;
  border-top: 1px solid #f0f0f0;
  display: flex;
  gap: 16px;
}

.message-actions >>> .ivu-btn-primary {
  background: linear-gradient(135deg, #9b59b6 0%, #8e44ad 100%);
  border-color: #9b59b6;
}

.message-actions >>> .ivu-btn-primary:hover {
  background: linear-gradient(135deg, #8e44ad 0%, #7d3c98 100%);
  border-color: #8e44ad;
}

.empty-card {
  display: flex;
  align-items: center;
  justify-content: center;
}

.empty-message {
  text-align: center;
  color: #999;
  padding: 60px 20px;
}

.empty-message p {
  margin-top: 20px;
  font-size: 16px;
}

.message-list::-webkit-scrollbar {
  width: 6px;
}

.message-list::-webkit-scrollbar-thumb {
  background-color: #d1c4e9;
  border-radius: 3px;
}

.message-list::-webkit-scrollbar-track {
  background-color: #f5f5f5;
}
</style>
