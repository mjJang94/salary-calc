# Vercel 배포용 파일
- index.html: 연봉 실수령액 계산기 (정적, 빌드 없음)
- about.html / privacy.html: 소개·개인정보처리방침
- robots.txt / sitemap.xml: 검색 노출용 (도메인은 실제 배포 주소로 교체 필요)
- vercel.json: cleanUrls 설정

## 배포 순서 (요약)
1. GitHub에 새 저장소 salary-calc 만들기 (Public)
2. 이 폴더 파일 6개를 GitHub 웹 업로드로 올리기
3. vercel.com에서 Continue with GitHub로 가입 (Hobby 무료)
4. New Project > 저장소 Import > Deploy
5. 나온 https://xxx.vercel.app 주소 확인
6. 실제 주소로 sitemap.xml, robots.txt, index.html canonical 교체 후 다시 push
