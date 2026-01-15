<!--
 - MineAdmin is committed to providing solutions for quickly building web applications
 - Please view the LICENSE file that was distributed with this source code,
 - For the full copyright and license information.
 - Thank you very much for using MineAdmin.
 -
 - @Author X.Mo<root@imoi.cn>
 - @Link   https://github.com/mineadmin
-->
<script setup lang="tsx">
import type { MaTableExpose } from '@mineadmin/table'
import useTable from '@/hooks/useTable.ts'

defineOptions({ name: 'welcome' })
const userinfo = useUserStore().getUserInfo()

useTable('table').then((table: MaTableExpose) => {
  table.setColumns([
    { label: '排名', prop: 'rank', width: 150, align: 'center' },
    { label: '标题', prop: 'title', align: 'center' },
    { label: '时间', prop: 'timer', width: 180, align: 'center',
      cellRender: ({ row }) => {
        return useDayjs(row.timer).fromNow()
      },
    },
  ])

  table.setData([
    { rank: '1', title: '经济日报：财政政策要精准提升…', timer: '2024-09-25 17:10:20' },
    { rank: '2', title: '双12遇冷，消费者厌倦了电商平…', timer: '2024-09-15 16:34:56' },
    { rank: '3', title: '致敬坚守战“疫”一线的社区工作…', timer: '2024-09-09 12:01:10' },
    { rank: '4', title: '普高还是职高？家长们陷入选择…', timer: '2024-09-05 14:20:07' },
    { rank: '5', title: '人民快评：没想到“浓眉大眼”的…', timer: '2024-09-03 10:43:36' },
  ])
})
</script>

<template>
  <div class="mine-layout">
    <div class="flex justify-between bg-white p-3 dark-bg-dark-8">
      <div class="flex gap-x-5">
        <el-avatar :src="userinfo?.avatar" :size="80">
          <span v-if="!userinfo?.avatar" class="text-5xl">{{ userinfo.username[0].toUpperCase() }}</span>
        </el-avatar>
        <div class="flex flex-col justify-center gap-y-2">
          <span class="text-xl">Hello world</span>
          <span class="text-sm text-dark-1 dark-text-gray-3">A - B - C</span>
        </div>
      </div>
    </div>

    <div class="justify-between lg:flex">
      <div class="mine-card w-auto lg:w-8/12">
        <div class="text-base">
          <div>进行中的项目</div>
        </div>
        <div class="grid grid-cols-1 mt-3 lg:grid-cols-3">
          <div class="run-list">
            <div class="flex items-center gap-x-3">
              <ma-svg-icon name="skill-icons:php-light" :size="30" />
              <div>
                Hypertext Preprocessor
              </div>
            </div>
            <div class="desc">
              即“超文本预处理器”，是在服务器端执行的脚本语言，尤其适用于Web开发并可嵌入HTML中。
            </div>
          </div>
          <div class="run-list">
            <div class="flex items-center gap-x-3">
              <ma-svg-icon name="ion:logo-javascript" :size="30" />
              <div>
                Javascript
              </div>
            </div>
            <div class="desc">
              JavaScript基于原型编程、多范式的动态脚本语言，并且支持面向对象、命令式、声明式、函数式编程范式。
            </div>
          </div>
          <div class="run-list !b-r-0">
            <div class="flex items-center gap-x-3">
              <ma-svg-icon name="akar-icons:github-fill" :size="30" />
              <div>
                Github
              </div>
            </div>
            <div class="desc">
              GitHub是一个面向开源及私有软件项目的托管平台，因为只支持Git作为唯一的版本库格式进行托管，故名GitHub。
            </div>
          </div>
          <div class="run-list !lg:b-b-0">
            <div class="flex items-center gap-x-3">
              <ma-svg-icon name="skill-icons:phpstorm-light" :size="30" />
              <div>
                PHP Storm
              </div>
            </div>
            <div class="desc">
              JetBrains 公司开发的一款商业的PHP集成开发工具，可深刻理解用户的编码，提供智能代码补全、即时错误检查。
            </div>
          </div>
          <div class="run-list !lg:b-b-0">
            <div class="flex items-center gap-x-3">
              <ma-svg-icon name="skill-icons:webstorm-light" :size="30" />
              <div>
                Web Storm
              </div>
            </div>
            <div class="desc">
              JetBrains 公司旗下一款 JavaScript 开发工具。已经被广大中国JS开发者誉为“Web前端开发神器”。
            </div>
          </div>
          <div class="run-list !b-r-0 !lg:b-b-0">
            <div class="flex items-center gap-x-3">
              <ma-svg-icon name="logos:chrome" :size="30" />
              <div>
                Google Chrome
              </div>
            </div>
            <div class="desc">
              该浏览器基于其他开源软件 WebKit 编写，目标是提升稳定、速度和安全性，并提供简单的使用者界面。
            </div>
          </div>
        </div>
      </div>
      <div class="mine-card w-auto !ml-3 lg:w-4/12 !lg:ml-0">
        <div class="text-base">
          <div>MineAdmin 入门及开发</div>
        </div>
        <div class="mt-3 p-2 text-sm leading-6">
          🎉🎉🎉 MineAdmin是基于Hyperf框架 和 Vue3+Vite5 开发的前后端分离权限管理系统，自适应多终端。特色：<el-text type="primary">
            后端 crud 生成 + 前端低代码 json 化配置
          </el-text>
        </div>
        <div class="p-2 text-sm text-gray-5 dark-text-[#ccc]">
          <ul class="ma-link">
            <li>
              官方网站：<el-link target="_blank" href="https://www.mineadmin.com">
                https://www.mineadmin.com
              </el-link>
            </li>
            <li>
              开发文档：<el-link target="_blank" href="https://doc.mineadmin.com">
                https://doc.mineadmin.com
              </el-link>
            </li>
            <li>
              应用市场：<el-link target="_blank" href="https://www.mineadmin.com/store">
                https://www.mineadmin.com/store
              </el-link>
            </li>
            <li>
              前端开发文档：<el-link target="_blank" href="https://doc.mineadmin.com/front/base/concept.html">
                https://doc.mineadmin.com
              </el-link>
            </li>
            <li>
              后端开发文档：<el-link target="_blank" href="https://doc.mineadmin.com">
                https://doc.mineadmin.com/backend/
              </el-link>
            </li>
            <li>
              Github：<el-link target="_blank" href="https://github.com/mineadmin/mineadmin">
                https://github.com/mineadmin/mineadmin
              </el-link>
            </li>
          </ul>
        </div>
      </div>
    </div>

    <div class="mine-card">
      <div class="text-base">
        <div>部门动态</div>
      </div>
      <ma-table ref="table" class="mt-5" />
    </div>
  </div>
</template>

<style lang="scss" scoped>
.run-list {
  @apply b-1 b-solid b-gray-1 dark-b-dark-3 p-3 b-l-0 b-t-0 b-r-0 lg:b-r-1
  transition-all duration-300
  hover-shadow dark-hover-shadow-dark-3
  ;

  .desc {
    @apply mt-3 text-sm leading-6 dark-text-[#888] text-gray-5
  }
}

.ma-link li {
  @apply flex items-center py-1.5;
}
</style>
