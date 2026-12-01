<template>
    <div class="phoneDownLoadWrapper">
      <img class="appicon" :src="getIconUrl()" alt="">
      <p class="title">{{this.appBaseData.appName}}</p>
      <div class="info">
        <div class="desc">版本：{{this.appVersionInfo.versionStr}}({{this.appVersionInfo.versionCode}})</div>
        <div>大小：{{(this.appVersionInfo.size/1024/1024).toFixed(1)}}M</div>
      </div>
      <p class="info">发布日期： {{ this.appVersionInfo.createDateStr }} </p>
      <div v-if="!showDownLoadBtn">
        <div>
          <el-input v-model="pwd" type="password" placeholder="请输入密码" class="pwd"></el-input>
        </div>
        <div>
          <el-button @click="clickSure" type="primary" round class="downloadBtn sureBtn">确定</el-button>
        </div>
      </div>

      <el-button v-if="showDownLoadBtn" @click="clickDownLoadBtn" class="downloadBtn" type="primary" round>
        <i :class="getPlatformIconClass(this.platformStr)"></i>
        下载安装
      </el-button>

      <!-- 关联应用提示与切换 -->
      <div class="merged-platform-wrapper" v-if="mergedApp">
        <button type="button" class="merged-platform-btn" @click="clickSwitchMergedApp">
          <i :class="getPlatformIconClass(mergedApp.platform)"></i>
          <span>切换至 {{ getPlatformName(mergedApp.platform) }} 版</span>
        </button>
      </div>
    </div>
</template>

<script type="text/ecmascript-6">
  export default {
    props: {
      appBaseData: {
        type: Object
      },
      appVersionInfo: {
        type: Object
      },
      platformStr: {
        type: String
      },
      mergedApp: {
        type: Object,
        default: null
      }
    },
    computed: {
      showDownLoadBtn() {
        if (this.appBaseData.installWithPwd !== 1 || this.pwd === this.appBaseData.installPwd) {
          return true
        } else {
          return false
        }
      }
    },
    data() {
      return {
        pwd: ''
      }
    },
    created() {},
    methods: {
      getPlatformIconClass(platform) {
        if (platform === 'ios') {
          return 'icon-ic_ios'
        } else if (platform === 'harmony') {
          return 'platformIcon-harmony'
        } else {
          return 'icon-ic_andr'
        }
      },
      getPlatformName(platform) {
        if (platform === 'ios') {
          return 'iOS'
        } else if (platform === 'harmony') {
          return 'HarmonyOS'
        } else if (platform === 'android') {
          return 'Android'
        }
        return platform || ''
      },
      getIconUrl() {
        return `${this.axios.defaults.baseURL}${this.appBaseData.icon}`
      },
      clickSure() {
        if (this.pwd !== this.appBaseData.installPwd) {
          this.$message.error('密码错误')
        }
      },
      clickDownLoadBtn() {
        this.$emit('clickDownLoadBtn')
      },
      clickSwitchMergedApp() {
        this.$emit('switchMergedApp')
      }
    }
  }
</script>

<style lang="scss">
  @use "../../common/scss/base" as *;

  .phoneDownLoadWrapper {
  }
  .phoneDownLoadWrapper .appicon {
    width: 126px;
    height: 126px;
    border-radius: 15px;
    margin-top: 100px;
  }
  .phoneDownLoadWrapper .info {
    display: flex;
    flex-direction: row;
    justify-content: center;
    color: #242A34;
    font-size: 14px;
    line-height: 20px;
    margin-top: 12px;
    opacity: 0.5;
  }
  .phoneDownLoadWrapper .pwd {
    width: 200px;
    height: 40px;
    border: solid 1px $mainColor;
    border-radius: 6px;
    margin-top: 12px;
    background-color: transparent;
  }
  .phoneDownLoadWrapper .downloadBtn {
    background-color: #8393F5;
    width: 200px;
    height: 44px;
    color: white;
    font-size: 14px;
    margin-top: 20px;
    border-color: transparent;
  }
  .phoneDownLoadWrapper .merged-platform-wrapper {
    margin-top: 20px;
    display: flex;
    justify-content: center;

    .merged-platform-btn {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 8px 18px;
      border-radius: 20px;
      background: rgba(100, 119, 242, 0.08);
      border: 1px solid rgba(100, 119, 242, 0.2);
      color: #6477F2;
      font-size: 13px;
      font-weight: 500;
      cursor: pointer;
      transition: background 0.2s;

      &:active {
        background: rgba(100, 119, 242, 0.2);
      }

      i {
        font-size: 14px;
      }
    }
  }
</style>
