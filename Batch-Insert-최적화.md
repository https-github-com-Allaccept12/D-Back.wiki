# 1. 도입 이유
프로젝트 내의 작품을 업로드하거나 게시물을 업로드 할 때, 내용에 같이 딸려가야 하는 리스트들이 있었다.<br/>
작품페이지의 경우 이미지가 개수 제한 없이 업로드 되며, 게시글의 경우 이미지와 태그 리스트가 같이 올라가게 된다.<br/>
이 때, 리스트로 올라가는 이미지나 태그의 개수만큼 저장을 하기 위해서, 기존에 스프링 데이터 jpa 에서 가지고 있는 save를 사용하다보니, 
리스트의 길이만큼 insert 쿼리가 삽입되는 부분때문에, 이를 효율적으로 진행하기 위해서 벌크로 데이터를 집어넣는 방법을 찾게 되었다. 

### 기존코드
```java
@Transactional
    public int createPost(Long accountId, PostRequestDto.PostCreate dto, List<MultipartFile> imgFile) {
        Account account = accountRepository.findById(accountId).orElseThrow(() -> new ApiRequestException(ErrorCode.NO_USER_ERROR));
        if (account.getPostCreateCount() >= 5) {
            throw new ApiRequestException(ErrorCode.DAILY_WRITE_UP_BURN_ERROR);
        }
        Post post = Post.of(account, dto);
        Post savedPost = postRepository.save(post);
        if(imgFile!=null){
            imgFile.forEach((file) -> {
                String img_url = fileProcessService.uploadImage(file);
                PostImage postImage = PostImage.builder().post(post).postImg(img_url).build();
                postImageRepository.save(postImage);
            });
        }
        setPostTag(dto.getHashTag(), savedPost);
        account.upPostCountCreate();
        return 5 - account.getPostCreateCount();
    }
```

# 2. 문제 상황

### 서비스단에서 변경되어 간단해진 코드
```java
@Transactional
    public int createPost(Long accountId, PostRequestDto.PostCreate dto, List<MultipartFile> imgFile) {
        Account account = accountRepository.findById(accountId).orElseThrow(() -> new ErrorCustomException(ErrorCode.NO_USER_ERROR));
        if (account.getPostCreateCount() >= 1000) {
            throw new ErrorCustomException(ErrorCode.DAILY_POST_WRITE_UP_BURN_ERROR);
        }
        Post post = Post.of(account, dto);
        Post savedPost = postRepository.save(post);
        setPostImage(imgFile, post);
        setPostTag(dto.getHash_tag(), savedPost);
        account.upPostCountCreate();
        return 5 - account.getPostCreateCount();
    }
```

