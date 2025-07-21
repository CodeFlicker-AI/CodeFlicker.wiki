

<span color="#dc11NaN">在 kwaipilot 中，你可以安装、禁用和卸载插件。</span>

## <span color="#dc11NaN">安装插件</span>

### <span color="#dc11NaN">从 Kwaipillot IDE 的插件市场安装</span>

1. <span color="#dc11NaN"> **打开插件市场** </span>
   - <span color="#dc11NaN">点击左侧导航栏「插件市场」图标</span>
   - <span color="#dc11NaN">界面左侧显示插件市场面板</span>
   - <img width="427" height="1026" alt="image" src="https://github.com/user-attachments/assets/026948cb-13c7-42fe-8d9a-83da84c6b5a5" />
3. <span color="#dc11NaN"> **搜索插件** </span>
   - <span color="#dc11NaN">在「未安装」列表中选择目标插件</span>
   - <span color="#dc11NaN">查看插件详情窗口（含说明/变更日志）</span>
5. <span color="#dc11NaN"> **完成安装** </span>
   - <span color="#dc11NaN">点击「安装」按钮</span>
   - <span color="#dc11NaN">安装完成后插件将出现在「已安装」列表</span>
   - <img width="1146" height="1032" alt="image" src="https://github.com/user-attachments/assets/34d8e036-2a5b-4941-ae90-d0401aff3237" />

### <span color="#dc11NaN">从 VS Code 市场安装</span>

<span color="#dc11NaN"> **提示** </span>

<span color="#dc11NaN"> **C/C++等依赖平台架构的插件需手动下载对应VSIX文件** </span>

1. <span color="#dc11NaN">访问</span> [VS Code 插件市场](https://marketplace.visualstudio.com/vscode)
2. <span color="#dc11NaN">搜索目标插件（如 Deno）</span>
   - <img width="2529" height="1217" alt="image" src="https://github.com/user-attachments/assets/13f3aab4-13a0-4887-9abc-63c524c2247c" />
4. <span color="#dc11NaN">进入插件详情页后：</span>
   - <span color="#dc11NaN">点击「Version History」</span>
   - <span color="#dc11NaN">提取以下信息（以 Deno 为例）：</span>
      - <span color="#dc11NaN">itemName → fieldA.denoland / fieldB.vscode-deno</span>
      - <span color="#dc11NaN">version.3.43.3</span>

<img width="2534" height="1295" alt="image" src="https://github.com/user-attachments/assets/db9e126d-8b10-4df9-82a5-658e4e73a161" />

4. <span color="#dc11NaN"> **构造下载链接** </span>
5. ```url
   https://marketplace.visualstudio.com/_apis/public/gallery/publishers/${fieldA}/vsextensions/${fieldB}/${version}/vspackage
   ```
6. <span color="#dc11NaN">示例：</span>
7. ```Plain Text
   https://marketplace.visualstudio.com/_apis/public/gallery/publishers/denoland/vsextensions/vscode-deno/3.43.3/vspackage
   
   ```
8. <span color="#dc11NaN"> **安装流程** </span>
   - <span color="#dc11NaN">浏览器下载完成后，将.vsix文件拖入 Kwaipillot IDE 插件市场面板</span>
   - <span color="#dc11NaN">自动完成安装</span>

### <span color="#dc11NaN">导入本地文件</span>

1. <span color="#dc11NaN">打开插件市场 → 点击「···」→「从 VSIX 安装」</span>
   - <img width="767" height="384" alt="image" src="https://github.com/user-attachments/assets/21667986-d183-4cb3-9040-7f9f9d9b625b" />
3. <span color="#dc11NaN">选择本地.vsix文件完成导入</span>

## <span color="#dc11NaN">禁用插件</span>

1. <span color="#dc11NaN">在「已安装」列表找到目标插件</span>
2. <span color="#dc11NaN">通过以下任一方式：</span>
   - <span color="#dc11NaN">悬浮点击「设置 → 禁用」</span>
   - <span color="#dc11NaN">进入详情页点击「禁用」</span>
   - <img width="1141" height="698" alt="image" src="https://github.com/user-attachments/assets/4a6e9622-45dc-4247-90ec-a3638b4175b0" />

## <span color="#dc11NaN">卸载插件</span>

1. <span color="#dc11NaN">在「已安装」列表找到目标插件</span>
2. <span color="#dc11NaN">通过以下任一方式：</span>
   - <span color="#dc11NaN">悬浮直接点击「卸载」</span>
   - <span color="#dc11NaN">进入详情页点击「卸载」</span>
   - <img width="1132" height="705" alt="image" src="https://github.com/user-attachments/assets/840679fa-589a-4457-aca0-b9e144f2904c" />

## <span color="#dc11NaN">常见问题</span>

<span color="#dc11NaN"> **Q：无法安装特定版本插件** </span> <span color="#dc11NaN">A：若插件依赖新版VSCode接口，请通过Version History下载历史版本</span> <img width="2880" height="1412" alt="image" src="https://github.com/user-attachments/assets/2bac4920-1777-4a49-a94f-7ea8ed55242b" />