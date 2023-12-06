Same logic as the bootstrap grid system but `browser first`.
Meaning, you first develop on your browser, then look at smaller screen and adapt the design.

## Includes
```scss
@include sm, md, lg, xl , xxl { };
@include smUp, mdUp, ... {};
@include smOnly, mdOnly, ... {};
@include sm-md, sm-lg, ... {}
```

## Example
```scss
p {
  font-size: 2em;

  @include xl {
    font-size: 1.5em;
  }

  @include sm {
    font-size: 1em;
  }

}
```

## Size
```scss
 $sm: 576px !default;
 $md: 768px !default;
 $lg: 992px !default;
 $xl: 1200px !default;
 $xxl: 1500px !default;

  @mixin sm {
    @media (max-width: #{$md - 1px}) {
      @content;
    }
  }

  @mixin smUp {
    @media (min-width: #{$sm - 1px}) {
      @content;
    }
  }

  @mixin smOnly {
    @media (min-width: #{$sm}) and (max-width: #{$md - 1px}) {
      @content;
    }
  }

  @mixin sm-md {
    @media (min-width: #{$sm}) and (max-width: #{$lg - 1px}) {
      @content;
    }
  }
```

## Explanation with graphics
### Grid size
![762d70704cd391715d1e4b45da6c8d71d037a4f9f1a2dc14fa751c6d27ceccd6-102907](https://github.com/rbalet/scss-opinionated/assets/44493964/f7092455-2cc4-41ae-978b-1601ce214f4e)

### `include md{}`
![498c392d91e78b60712c682b0b0e6f39b24c684371726487ef06bd185c23ce1c-102908](https://github.com/rbalet/scss-opinionated/assets/44493964/5eacb130-e9b0-4bce-b381-5235cc47f68e)

### `include mdOnly{}`
![c2e76e8cdff7d52612697cb412f8ae716fdba5f0bc3460a830e3afdb36582451-102909](https://github.com/rbalet/scss-opinionated/assets/44493964/8b0501f0-53e3-4057-9114-ee5f6f47bfdd)

### `include mdUp{}`
![cd40b7bc3708ecd0827d57ede87c453c2cbb54c221d13bf5286498d59cfef05d-102910](https://github.com/rbalet/scss-opinionated/assets/44493964/e0ad7618-870b-4a7a-abe0-128a5df04516)

### `include md-lg{}`
![Uploading 3c698c627bdd80580ff0fb8c35363273dadd4d5877a9497255b362ec73b3f979-102911.svg…]()
