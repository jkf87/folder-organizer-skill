---
description: 현재 작업 중인 어느 디렉토리에서든 동작할 수 있도록 확장자 기반의 범용 카테고리를 활용한 자동 정리 워크플로우 (넘버링, 2수준 평탄화, 파일 매핑, 중복 해시 식별)
---

# 📁 범용 폴더 자동 정리 워크플로우 (Universal Folder Organizer)

이 워크플로우는 특정 폴더(Downloads)에 국한되지 않고, **어느 폴더에서나 보편적으로 사용할 수 있도록 파일 포맷(확장자)을 기반으로 카테고리를 추상화**한 AI 행동 지침입니다. 

// turbo-all

## 1단계: 중복 파일 보고서 생성
파일 해시를 계산하여 완전히 동일한 내용의 파일 목록을 찾아냅니다. 099-기타 폴더에 '중복파일보고서.json'을 생성합니다.

```powershell
$targetPath = (Get-Location).Path
$etcPath = Join-Path $targetPath "099-기타"; if (!(Test-Path -LiteralPath $etcPath)) { New-Item $etcPath -ItemType Directory | Out-Null }
$hashDict = @{}; Get-ChildItem $targetPath -Recurse -File | Where-Object { $_.Name -notmatch "desktop.ini|보고서.json" } | ForEach-Object { try { $h = (Get-FileHash "\\?\$($_.FullName)" -Algorithm SHA256 -ErrorAction SilentlyContinue).Hash; if ($h) { if (!$hashDict.ContainsKey($h)) { $hashDict[$h] = @() }; $hashDict[$h] += $_.FullName } } catch {} }
$dups = @(); foreach ($k in $hashDict.Keys) { if ($hashDict[$k].Count -gt 1) { $dups += [PSCustomObject]@{Hash=$k; Count=$hashDict[$k].Count; Paths=($hashDict[$k] -join ", ")} } }
if ($dups.Count -gt 0) { $dups | ConvertTo-Json -Depth 3 | Out-File "$etcPath\중복파일보고서.json" -Encoding UTF8 }
```

## 2단계: 범용 카테고리(확장자 기반) 넘버링 적용
특정 업무(예: 방송실공사)에 얽매이지 않고, 문서를 종류별로 나누는 가장 범용적이고 추상화된 1수준 폴더들을 세팅합니다. 

```powershell
$targetPath = (Get-Location).Path
# 어디서든 쓰이는 범용 카테고리로 추상화
$categories = @{
    "문서"="001-문서"; "이미지"="002-이미지"; "압축파일"="003-압축파일";
    "프로그램"="004-프로그램_설치"; "영상_음향"="005-미디어"; "소스코드"="006-소스코드";
    "기타"="099-기타"
}
# 만약 기존에 '문서' 나 '이미지' 등의 이름으로 폴더가 있었다면 001-문서 형식으로 변경
foreach ($k in $categories.Keys) { $old = Join-Path $targetPath $k; if (Test-Path -LiteralPath $old) { Rename-Item -LiteralPath $old -NewName $categories[$k] -Force -ErrorAction SilentlyContinue } }
```

## 3단계: 구조 평탄화 (Depth 제한)
3수준(Depth 3) 이상의 하위 디렉토리에 위치한 파편화된 파일을 모두 2수준으로 강제 이동시키고 깊고 빈 폴더는 단숨에 제거합니다.

```powershell
$targetPath = (Get-Location).Path
$l1Folders = Get-ChildItem $targetPath -Directory | Where-Object Name -match '^\d{3}-'
foreach ($l1 in $l1Folders) {
    $l2Folders = Get-ChildItem "\\?\$($l1.FullName)" -Directory
    foreach ($l2 in $l2Folders) {
        $files = Get-ChildItem "\\?\$($l2.FullName)" -Recurse -File
        foreach ($f in $files) {
            if ($f.Directory.FullName -ne $l2.FullName) {
                # 이름 충돌 방지를 위해 하위 경로명을 접두사로 사용
                $p = $f.Directory.FullName.Substring($l2.FullName.Length+1) -replace '\\|:','_'
                $nn = "${p}_$($f.Name)"
                Rename-Item "\\?\$($f.FullName)" -NewName $nn -Force -PassThru -ErrorAction SilentlyContinue | Move-Item -Destination "\\?\$($l2.FullName)" -Force -ErrorAction SilentlyContinue
            }
        }
        # 불필요해진 3단계 이상 폴더 삭제
        Get-ChildItem "\\?\$($l2.FullName)" -Recurse -Directory | Sort-Object FullName -Descending | Remove-Item -Force -Recurse -ErrorAction SilentlyContinue
    }
}
```

## 4단계: 개별 루트 파일 자동 매핑 (확장자 기반)
루트 경로에 널부러진 파일들을 이름 대신 **파일 확장자**를 바탕으로 범용 폴더로 자동 매핑합니다.
이 방식은 어떤 폴더에서 코드를 돌리든 가장 완벽하게 파일들을 분류해 냅니다.

```powershell
$targetPath = (Get-Location).Path
$rootFiles = Get-ChildItem $targetPath -File | Where-Object { $_.Name -notmatch "desktop.ini|ps1|md|yaml" }
foreach ($f in $rootFiles) {
    $n = $f.Name
    $ext = $f.Extension.ToLower()
    $d = "099-기타"
    
    if ($ext -match "\.(doc|docx|hwp|hwpx|xls|xlsx|ppt|pptx|txt|pdf|csv|rtf|ods|odt)$") { $d = "001-문서" }
    elseif ($ext -match "\.(jpg|jpeg|png|gif|bmp|svg|ai|psd|webp|tiff)$") { $d = "002-이미지" }
    elseif ($ext -match "\.(zip|rar|7z|tar|gz|alz|egg)$") { $d = "003-압축파일" }
    elseif ($ext -match "\.(exe|msi|apk|dmg|pkg)$") { $d = "004-프로그램_설치" }
    elseif ($ext -match "\.(mp4|avi|mp3|wav|mkv|mov|flac|wmv)$") { $d = "005-미디어" }
    elseif ($ext -match "\.(js|py|html|css|json|xml|java|c|cpp|cs|php)$") { $d = "006-소스코드" }
    
    $destFolder = Join-Path $targetPath $d
    if (!(Test-Path -LiteralPath $destFolder)) { New-Item $destFolder -ItemType Directory | Out-Null }
    Move-Item "\\?\$($f.FullName)" "$destFolder\$n" -Force -ErrorAction SilentlyContinue
}
```

## 5단계: 완료 보고
모든 실행이 완료되면 사용자에게 성공적으로 작업이 완료되었음을 알립니다. 099-기타 폴더의 중복 파일 리포트 생성 여부도 안내합니다.
